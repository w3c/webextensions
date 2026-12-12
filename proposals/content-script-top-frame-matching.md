# Proposal: Content Script Top Frame Origin Matching

**Summary**

Allow content script registrations (static and dynamic) to be restricted by the origin of the top-level document, using standard match patterns ([MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Match_patterns), [Chrome Docs](https://developer.chrome.com/docs/extensions/develop/concepts/match-patterns)). This lets extensions implement per-site blocklists and allowlists that behave the way users expect, without injecting a script only to have it exit.

**Document Metadata**

*   **Author:** [Polywock](https://github.com/polywock)
*   **Sponsoring Browser:** *(Seeking browser sponsorship)*
*   **Status:** Draft *(Seeking feedback and browser interest)*
*   **Proposal Champions:** [Dave Vandyke](https://github.com/kzar), [Carlos Jeurissen](https://github.com/carlosjeurissen), [Raymond Hill](https://github.com/gorhill), [Polywock](https://github.com/polywock)
*   **Created:** 2025-03-30
*   **Related Issues and PRs:**
    *   [w3c/webextensions#763](https://github.com/w3c/webextensions/issues/763) (tracking issue)
    *   [w3c/webextensions#802](https://github.com/w3c/webextensions/pull/802) (this proposal)
    *   [w3c/webextensions#117](https://github.com/w3c/webextensions/issues/117), [w3c/webextensions#668](https://github.com/w3c/webextensions/issues/668) (closed in favor of #763)
    *   [Chromium Issue 40202338](https://issues.chromium.org/issues/40202338)

## Motivation

### Objective

Content script matching today looks only at the URL of the frame being injected. This proposal adds a second, optional filter on the **origin of the top-level document**, so that an extension can say "run in every frame of pages on these sites" or "never run on pages of these sites".

### Use Cases

1.  **Intuitive site blocking and allowing.** Many extensions let users disable them on a specific site. The usual implementation adds the site to `excludeMatches` on a dynamic content script with `allFrames: true`. Because `excludeMatches` is evaluated per frame, the result does not match what the user asked for:
    *   The user blocks `https://example.com/*`, but the script still runs on `https://example.com/page` inside any embedded iframe from another origin.
    *   The user visits `https://anothersite.com/`, which embeds an `example.com` iframe. The script is suppressed inside that iframe, although the user only meant to disable the extension when visiting `example.com` itself.

    With this proposal:

    ```js
    await browser.scripting.registerContentScripts([{
      id: "dark-theme",
      matches: ["https://*/*"],
      excludeTopFrameMatches: ["https://www.example.com/*"],
      allFrames: true,
      js: ["force_dark_theme.js"]
    }])
    ```

2.  **Security.** A script registered with `all_frames: true` can be limited to pages whose top-level origin the developer expects. This keeps the script out of unrelated or sensitive embedding contexts and reduces the impact of vulnerabilities in the script or its dependencies.

3.  **Performance.** The browser skips injection entirely, instead of injecting a script into every frame of every tab so that it can decide to do nothing (see [Existing Workarounds](#existing-workarounds)).

### Known Consumers

"Disable on this site" is an established pattern across the extension ecosystem, including content blockers, privacy tools, dark-mode and accessibility extensions. Developer demand is recorded in [#763](https://github.com/w3c/webextensions/issues/763), [#117](https://github.com/w3c/webextensions/issues/117), [#668](https://github.com/w3c/webextensions/issues/668) and [Chromium issue 40202338](https://issues.chromium.org/issues/40202338).

## Specification

This proposal extends content script definitions in `manifest.json` and in the scripting API (`scripting.registerContentScripts`, `scripting.updateContentScripts`, `scripting.getRegisteredContentScripts`).

### Schema

#### Manifest `content_scripts` Entry

Two optional properties are added to each entry of the `content_scripts` array.

```json5
{
  // ... existing properties such as "matches", "exclude_matches", "all_frames"

  // If present: only inject if the top-level document's origin matches at
  // least one of these patterns.
  "top_frame_matches": ["MatchPattern"],

  // If present and non-empty: do not inject if the top-level document's
  // origin matches any of these patterns.
  "exclude_top_frame_matches": ["MatchPattern"]
}
```

`MatchPattern` is a string containing a single match pattern, subject to the restrictions in [Pattern validation](#pattern-validation).

#### `scripting.RegisteredContentScript` Type

```typescript
dictionary RegisteredContentScript {
  // ... existing properties such as "matches", "excludeMatches", "allFrames"

  // If present: only inject if the top-level document's origin matches at
  // least one of these patterns.
  MatchPattern[]? topFrameMatches;

  // If present and non-empty: do not inject if the top-level document's
  // origin matches any of these patterns.
  MatchPattern[]? excludeTopFrameMatches;
}
```

`scripting.getRegisteredContentScripts()` returns both properties when they were set. Both follow `persistAcrossSessions` like the rest of the registration.

### Behavior

#### Pattern validation

When processing `content_scripts` from `manifest.json`, or a call to `scripting.registerContentScripts()` or `scripting.updateContentScripts()`:

1.  Every pattern in `topFrameMatches` and `excludeTopFrameMatches` must be a valid match pattern, parsed with the same rules the browser applies to `matches` and `excludeMatches`.
2.  Every pattern should have the wildcard path `/*`, or be `<all_urls>`. Only the origin is matched, so the browser may treat a pattern with any other path (for example `/foo` or `/bar/*`) as an error. A browser that accepts such a pattern ignores its path. Extensions should always use `/*`.
3.  Empty arrays are valid for both properties.
4.  Validation errors are handled as follows:
    *   **Static declarations:** a manifest parsing error that prevents the extension from loading.
    *   **Dynamic API calls:** the returned promise is rejected with a descriptive error, such as `Match patterns for topFrameMatches must have the path "/*".` or `Invalid match pattern in excludeTopFrameMatches: "..."`. No registration in the call is applied.

An invalid pattern is never silently dropped. Dropping an entry from `excludeTopFrameMatches` would cause the script to run on a site the developer or user meant to exclude.

#### Injection logic

A content script is injected into a document if and only if all of the following hold:

1.  All existing checks on the document's own URL and context pass (`matches`, `excludeMatches`, `includeGlobs`, `excludeGlobs`, `allFrames`, host permissions, and so on).
2.  If `topFrameMatches` is present, the [top-level document's origin](#determining-the-top-level-documents-origin) matches at least one of its patterns. An empty `topFrameMatches` array therefore means the script never runs.
3.  If `excludeTopFrameMatches` is present and non-empty, the top-level document's origin matches none of its patterns. An empty `excludeTopFrameMatches` array is equivalent to omitting the property.

`excludeTopFrameMatches` takes precedence over `topFrameMatches`, in the same way that `excludeMatches` takes precedence over `matches`. There are no glob equivalents of the new properties.

The check is made once, when the browser decides whether to inject into a document. Registration changes affect future document loads only; scripts already injected keep running, as with `excludeMatches` today.

#### Determining the top-level document's origin

The **top-level document** of a document is the active document of the top-level traversable that contains it. For a document that is itself top-level, it is that document. Pages that are prerendered or held in the back/forward cache each have their own top-level document; the active page of the tab is not substituted.

The **top-level document's origin** is determined as follows:

1.  Run the [Determine the URL for matching a document](https://w3c.github.io/webextensions/specification/index.html#determine-the-url-for-matching-a-document) algorithm on the top-level document, with `match_origin_as_fallback` set to `true`. The script's own `match_about_blank` and `match_origin_as_fallback` settings do not affect this step.
2.  If the algorithm returns null, the origin is [undeterminable](#undeterminable-origins).
3.  Otherwise, reduce the returned URL to its scheme, host and port, with the path `/` and no query or fragment. This URL is what the patterns are matched against. Ports are treated as they are for `matches`.

Consequences of reusing this algorithm:

*   A top-level `about:blank` or `blob:` document is matched by the origin it inherited.
*   A top-level `https:` document that has an opaque origin because of `Content-Security-Policy: sandbox` is still matched by its URL.
*   A top-level `file:` document is matched by `file:///*`.

#### Undeterminable origins

If the top-level document's origin is undeterminable and the script has `topFrameMatches` present, or `excludeTopFrameMatches` present and non-empty, the browser must not inject the script.

In practice this covers:

*   Top-level documents whose scheme is not `http`, `https` or `file`, such as extension pages and browser UI pages that embed web content.
*   Top-level `data:` documents and other documents with an opaque origin and no usable precursor origin.

Note for developers: a script that only uses `excludeTopFrameMatches` stops running in web frames embedded in such pages as soon as the list becomes non-empty. This is the conservative choice. The alternative, treating an undeterminable origin as matching no pattern, would keep such scripts running there but would inject where the top-level context is unknown.

### New Permissions

No new permissions are required. The new properties only restrict where a content script runs. Injection still requires the host permissions implied by `matches`, and existing permission warnings remain accurate. An extension does not need host permission for a top-level origin in order to name it in a pattern.

## Security and Privacy

### Exposed Sensitive Data

The feature gives a content script one new, limited signal: whether the top-level document's origin matched the registration's patterns.

In most cases the script could already learn this. `location.ancestorOrigins` is available in all major engines, and an extension with the `tabs` permission or host access to the top-level site can read the tab's URL from its background context.

There is one case where the signal is new. An embedder can keep its origin out of an embedded frame's `ancestorOrigins` with the iframe `referrerpolicy` attribute. An extension that has host access to the embedded frame's origin, but not to the top-level site, could register several scripts with different `topFrameMatches` values and observe which one runs. That reveals the embedder's origin where the web platform would have hidden it from the frame.

We consider this acceptable:

*   The extension must already hold host permission for the embedded frame and must choose the candidate origins in advance.
*   Only an origin is revealed, never a path or other page content.
*   The same information is available to any extension with the commonly granted `tabs` permission.

### Abuse Mitigations

The properties cannot expand where a script runs.

### Additional Security Considerations

The feature supports least privilege: scripts stay out of top-level contexts the developer did not intend, including contexts the user has explicitly opted out of. A browser without support ignores the static keys and injects wherever `matches` allows, so extensions that rely on `top_frame_matches` for security should set a minimum browser version or register the script dynamically.

## Alternatives

### Existing Workarounds

Developers can approximate the behavior, with worse performance and security, as follows:

1.  Register a content script with broad `matches` (for example `<all_urls>`) and `all_frames: true`.
2.  In the script, determine the top-level origin from `location.ancestorOrigins`, or by messaging the background context.
3.  Read the user's blocklist or allowlist from `browser.storage`.
4.  Exit early if the top-level origin is blocked or not allowed.

**Limitations:**

1.  **Inefficiency:** The script is still injected into every matching frame of every tab, possibly hundreds of times, only to exit.
2.  **Asynchronous:** Reading `browser.storage` is asynchronous. A script that must act synchronously at `document_start` cannot reliably stop itself before some of its code has run.
3.  **Unreliable origin:** `location.ancestorOrigins` can be redacted by the embedder's referrer policy, and a round trip to the background context adds further delay.
4.  **Attack surface:** The script is still present on sites the user meant to exclude, where vulnerabilities in it or its dependencies remain reachable.
5.  **Conflicts:** Injection alone, especially into the `MAIN` world, can conflict with page code through polyfills or bundler runtime code. These conflicts are hard to diagnose.

### Related Proposals

*   **Synchronous data for content scripts** ([#793](https://github.com/w3c/webextensions/pull/793), and the content script parameters idea in [#668](https://github.com/w3c/webextensions/issues/668)) would remove the asynchronous limitation of the workaround. The script would still be injected, so the performance, attack-surface and conflict limitations remain. The two proposals are complementary.
*   **`declarativeNetRequest` top-level domain conditions.** Chrome 141 added `topDomains` and `excludedTopDomains` rule conditions, which apply the same idea to network requests. This proposal brings content scripts in line.
