# Proposal: `runtime.getFrameId()` API

**Summary**

Add `runtime.getFrameId(target)`, a synchronous extension API that returns the integer `frameId` for a `WindowProxy` or frame element, or `-1` if no frame exists.

**Document Metadata**

**Author:** evasu0

**Sponsoring Browser:** Google Chrome

**Created:** 2026-12-09

**Related Issues:**

* https://github.com/w3c/webextensions/issues/12
* https://github.com/w3c/webextensions/issues/77
* https://github.com/w3c/webextensions/issues/90

## Motivation

### Objective

Provide a synchronous way for extension pages and content scripts to get the `frameId` of a target window or frame element, matching the `frameId` used by existing extension APIs (`runtime.MessageSender`, `runtime.getContexts()`, `tabs`, `scripting`, `webNavigation`, `webRequest`, `declarativeNetRequest`, `contextMenus`, `cookies`, etc.).

Firefox, Safari, and Orion already ship `runtime.getFrameId()`. Standardizing it brings cross-browser parity and removes slow or over-privileged workarounds.

`runtime.getFrameId()` complements `runtime.getDocumentId()`. While `documentId` identifies a single document instance, `frameId` identifies the frame container and remains stable across navigations.

#### Use Cases

* **Identifying child frames from a parent context:** Pass an `<iframe>` (or `<frame>`, `<embed>`, `<object>`, or its `contentWindow`) directly to `runtime.getFrameId()` to target or correlate it with messaging, scripting, or network APIs without injecting into the child frame first.
* **Synchronous `document_start` identification:** Get the current frame's ID immediately (`runtime.getFrameId(window)`) without an async round-trip to a background script.
* **Track frames across navigations:** Unlike `documentId`, `frameId` identifies the frame container and stays stable across navigations.
* **Least-privilege alternative to `webNavigation`:** Extensions no longer need to request the `webNavigation` permission, which exposes user browsing history, solely to look up frame IDs.

### Known Consumers

Password managers, privacy and content-filtering extensions, developer tools, UI wrapper extensions, and cross-browser extensions (see [w3c/webextensions#12](https://github.com/w3c/webextensions/issues/12) and [w3c/webextensions#77](https://github.com/w3c/webextensions/issues/77)).

## Specification

### Schema

```ts
namespace browser.runtime {
  type Target =
    | WindowProxy
    | HTMLIFrameElement
    | HTMLFrameElement
    | HTMLEmbedElement
    | HTMLObjectElement;

  /**
   * Returns the frame ID of the specified WindowProxy or frame element,
   * or -1 if the frame does not exist.
   */
  export function getFrameId(target: Target): number;
}
```

### Behavior

* **Return value:** Returns `0` for the primary main frame, and a non-zero integer for child frames matching the `frameId` exposed by other extension APIs. The `frameId` is scoped to the frame container and persists across navigations.
* **No active frame (`-1`):** Returns `-1` when `target` is a valid type with no active frame.
* **Cross-origin subframes:** Works synchronously for cross-origin frame elements and `WindowProxy` objects (including out-of-process iframes and cross-origin `window.open()` targets), provided the caller holds a reference to `target`.
* **Available contexts:** Exposed in extension contexts and content scripts that have a DOM/window environment; not exposed in extension service workers (`runtime.getFrameId` is `undefined`).
* **Errors:** Throws synchronously if `target` is omitted, is not one of the supported target types, or is a `<fencedframe>` element (fenced frames use an isolated frame tree and are unsupported).

#### Impact on Existing APIs

No existing API schemas change. However, browsers that currently expose sequential internal identifiers as child `frameId` values must migrate all `frameId`-producing and `frameId`-consuming APIs together to a single non-sequential ID space. That ensures `runtime.getFrameId()` and every other extension API return and accept identical IDs.

### New Permissions

No new permissions are needed. Calling `runtime.getFrameId()` requires already holding a DOM reference to the target window or frame element.

## Security and Privacy

### Exposed Sensitive Data

None, provided child `frameId` values are non-sequential (see below). The primary main frame always returns `0`.

### Abuse Mitigations

* Grants no new host permissions or cross-origin DOM access.
* `<fencedframe>` elements throw a synchronous error which prevents an embedder's content script from probing fenced frame state.

### Additional Security Considerations

* **Non-sequential child IDs:** Child `frameId` values must not expose a global, monotonically increasing counter, which would leak cross-tab frame creation activity. Browsers whose internal frame IDs are sequential must map them to collision-free random integers consistently across all `frameId`-producing and consuming APIs.
* **Non-secret replication:** Any frame ID replicated to parent renderer processes to support synchronous cross-origin OOPIF lookups must be treated as strictly non-secret and never used for IPC authorization.
* **Cross-navigation races:** Because `frameId` persists across navigations, browser APIs consuming `frameId` must still enforce host permissions and frame checks at execution time. Extensions needing document-specific targeting should use `runtime.getDocumentId()`.

## Alternatives

### Existing Workarounds

1. Request the `webNavigation` permission to observe frame events and track frame IDs. This exposes all of the user's browsing history and still does not directly map an `<iframe>` DOM element to its `frameId`.
2. Coordinate via `window.postMessage()` with a content script inside the target frame and send a `runtime.sendMessage()` round-trip to the background script to read `sender.frameId`. This wakes up the background context, adds async latency, fails if injection isn't possible, and risks leaking data or breaking sites via `window.postMessage()`.

### Open Web API

`frameId` is an extension-only identifier and should not be exposed to unprivileged web pages.

## Implementation Notes

* Matches Firefox, Safari, and Orion behavior by returning `-1` for missing/detached frames and throws an error on `<fencedframe>` elements (which are not supported on Firefox, Safari, and Orion).

## Future Work

* Globally unique `frameId` values across tabs and windows (https://github.com/w3c/webextensions/issues/90)
* Complementary document-scoped identification via `runtime.getDocumentId()` (https://github.com/w3c/webextensions/issues/800)
