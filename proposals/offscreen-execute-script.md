# Proposal: `offscreen.executeScript()`

**Summary**

This proposal adds `offscreen.executeScript()`, allowing extensions to run
scripts in an offscreen document without manually managing its lifecycle.

**Document Metadata**

**Author:** @anhmvc

**Sponsoring Browser:** Google Chrome

**Contributors:** N/A

**Created:** 2026-12-18

**Related Issues:** https://github.com/w3c/webextensions/issues/881

## Motivation

### Objective

Service workers have no DOM. To use a DOM API today, an extension has to package
an HTML file, call `offscreen.createDocument()`, send the document a message,
wait for the reply, and call `offscreen.closeDocument()`.

`offscreen.executeScript()` replaces those steps with one call. The browser
creates the offscreen document when none exists, runs the script in it, returns
the result, and closes the document once it is no longer in use.

#### Use Cases

- Parse HTML or XML with `DOMParser`, for example to extract data from fetched
  markup or to read an RSS feed.
- Write to the clipboard with `navigator.clipboard.writeText()`.
- Create `Blob` object URLs.
- Measure text or draw with a 2D canvas.
- Play audio or record media with `AudioContext` and `MediaRecorder`.

### Known Consumers

No extension has committed to using this API yet. We expect interest from
extensions that need DOM APIs from a service worker, such as:

- Web clippers and page archivers, for example
  [SingleFile](https://github.com/gildas-lormeau/SingleFile).
- Credential managers that copy passwords or one-time codes, for example
  [Bitwarden](https://github.com/bitwarden/clients/tree/main/apps/browser).
- Feed readers, for example [Feedbro](https://nodetics.com/feedbro/).

Developers asked for this capability in
[w3c/webextensions#881](https://github.com/w3c/webextensions/issues/881) and
[w3c/webextensions#91](https://github.com/w3c/webextensions/issues/91).

## Specification

### Schema

We will add one method, `executeScript()`, to the `offscreen` namespace. Its
shape roughly matches
[`scripting.executeScript()`](https://developer.chrome.com/docs/extensions/reference/api/scripting#method-executeScript)
and
[`userScripts.execute()`](https://developer.chrome.com/docs/extensions/reference/api/userScripts#method-execute).
It takes an `injection` object and returns a promise of an `InjectionResult`
array.

```javascript
browser.offscreen.executeScript({
  reasons: Reason[],        // Required. Same enum as createDocument()
  justification: string,    // Required. Same meaning as createDocument()
  func: Function,           // Function to run. Exactly one of func or files
  args: any[],              // Optional. JSON-serializable arguments for func
  files: string[],          // Packaged script files. Exactly one of func or files
}) : Promise<InjectionResult[]>  // One result, for the offscreen document

interface InjectionResult {
  result: any,              // The script's return value
}
```

The full schema follows:

```webidl
callback InjectedFunction = any();

dictionary ScriptInjection {
  // The reason(s) the extension is using the offscreen document.
  required sequence<Reason> reasons;

  // A developer-provided string that explains, in more detail, the need for
  // the background context. The user agent _may_ use this in display to the
  // user.
  required DOMString justification;

  // A JavaScript function to inject. This function will be serialized, and
  // then deserialized for injection. This means that any bound parameters
  // and execution context will be lost.
  // Exactly one of <code>files</code> or <code>func</code> must be
  // specified.
  [serializableFunction] InjectedFunction func;

  // The arguments to pass to the provided function. This is only valid if
  // the <code>func</code> parameter is specified. These arguments must be
  // JSON-serializable.
  sequence<any> args;

  // The path of the JS files to inject, relative to the extension's root
  // directory.
  // Exactly one of <code>files</code> or <code>func</code> must be
  // specified.
  sequence<DOMString> files;
};

dictionary InjectionResult {
  // The result of the script execution.
  any result;
};

partial interface Offscreen {
  // Executes a script in an offscreen document context.
  // |injection|: The details of the script to inject.
  // |Returns|: Promise that resolves upon completion of the injection. The
  // resulting array contains the result of execution in the offscreen document.
  // |PromiseValue|: results
  static Promise<sequence<InjectionResult>> executeScript(
      ScriptInjection injection);
};
```

This API defines its own `ScriptInjection` dictionary rather than reusing
`scripting.ScriptInjection` because offscreen documents require `reasons` and
`justification` instead of a tab-based `target`. `ScriptInjection` has no
`url`, `target`, or `world`. The target is implicit because an extension has at
most one offscreen document per profile. There is no option to pass code as a
string.

### Behavior

#### Document creation and reuse

An extension can have only **ONE** offscreen document per profile, with one
exception described under `offscreen.createDocument()`
[below](#offscreencreatedocument).

`executeScript()` uses the same profile as `createDocument()` would for the
calling context.

- If no offscreen document exists, the browser creates one with the `reasons`
  and `justification` from the call. The document is a default empty page on
  the extension's origin that the browser generates, not an HTML file packaged
  by the extension. This proposal calls this an "auto-created document".
- If an offscreen document exists, the script runs in it.

#### Requiring "reasons"

`reasons` and `justification` are **required** on every call, and `reasons`
**MUST** name at least one reason, as with `createDocument()`. They declare
why the extension needs the document, for attribution, review, and abuse
defense.

The reasons for the call that creates an auto-created document select its
lifetime enforcer, described below. Reasons do not affect whether a call is
accepted when a document already exists, so calls with different reasons can
share one document and run concurrently.

#### Document lifecycle

##### Creation

The lifetime enforcer of an auto-created document is set when the document is
created, from the reasons of the call that creates it. A later call with other
reasons does not change it.

##### In use

- A document is not closed by a lifetime enforcer while a script is running in
  it.
- A call counts as finished when the injected function returns or, if it
  returns a promise, when that promise settles. Timers, listeners, and other
  work the script leaves behind do not keep the document open and are lost
  when it closes. To keep the document open until such work is done, the
  function must return a promise that settles when the work is done.
- A script whose promise never settles keeps the document open. The extension
  can recover by calling `closeDocument()`. A browser *may* choose to define
  an "execution timeout" to close a document and shut down a script that is
  taking too long.

##### Teardown

- If a document was created with `createDocument()` and was reused,
  `executeScript()` **NEVER** closes it. The extension closes it with
  `closeDocument()`, as today (or it's closed by the browser).
- If a document was auto-created, `executeScript()` closes it after a
  browser-defined short "idle time" after its last `executeScript()` call
  finishes. A call inside that window reuses the document and restarts the
  timer. We do not close the document immediately, because sequential calls
  would then create and destroy a document each time.
  - Chrome will use a 5-second "idle time".
- If a reason has its own lifetime enforcer, an auto-created document uses that
  enforcer in place of the idle enforcer.

#### Interaction with existing methods

##### offscreen.createDocument()

`createDocument()` is unchanged when the existing document was created with
`createDocument()`. It is rejected because only one manually-created document
is allowed.

When an auto-created document exists, `createDocument()` behaves as follows:

- If no script is running in it, the browser closes it and creates the
  requested document.
- If a script is running in it, the browser creates the requested document and
  lets the script finish in the existing auto-created document. The proposal
  calls this the "overlap period" (*).
  - The auto-created document terminates immediately when its last script
    finishes, with no idle period.
  - While the document created by `createDocument()` exists, all
    `executeScript()` calls use it.

##### offscreen.hasDocument() / runtime.getContexts()

Both report an auto-created document like any other offscreen document.

(*) During the "overlap period", `runtime.getContexts()` returns both offscreen
documents.

##### offscreen.closeDocument()

`closeDocument()` closes an auto-created document like any other offscreen
document. If the auto-created document closes for any reason while a script is
running, the pending `executeScript()` promise is rejected with an error.

(*) During the "overlap period", `closeDocument()` closes both offscreen
documents.

#### Script execution

The browser waits for the document to finish loading, then runs `func` with
`args`, or the `files`, in the document's main frame. A call that arrives while
the document is still loading waits for it.

#### Shared global state and non-determinism

Scripts run in a shared offscreen document, so a script that changes global
state affects later scripts. Whether that state is still there depends on
whether the browser closed the document between calls, which the extension
cannot predict. This non-deterministic behavior is consistent with
[`scripting.executeScript()`](https://developer.chrome.com/docs/extensions/reference/api/scripting#method-executeScript)
and
[`userScripts.execute()`](https://developer.chrome.com/docs/extensions/reference/api/userScripts#method-execute).
Scripts used with `executeScript()` should therefore have no side effects.

#### Rejected calls

The `executeScript()` promise is rejected with an error when:

- The arguments are invalid
- A file could not be loaded
- The script threw an error
- The document closed before the script finished

### New Permissions

N/A. The method requires the existing `offscreen` permission and adds no
warning. It does not require the `scripting` permission, because it cannot
target web pages and gives the extension nothing it cannot already do with
`createDocument()` and runtime messaging.

### Manifest File Changes

No new manifest fields.

## Security and Privacy

### Exposed Sensitive Data

None. The script runs in the extension's own origin and the result goes back to
the same extension.

### Abuse Mitigations

An extension could try to use this method to run remotely hosted code. The
method does not accept code as a string. `func` must be a function object,
`args` must be JSON-serializable, and `files` must be in the extension package.
These are the same limits as `scripting.executeScript()`.

An extension could try to use this method to keep a document open indefinitely.
An auto-created document stays open only while a call is running, for a
specified "idle time" afterwards, or while a reason-specific enforcer such as
audio playback keeps it open. These limits are never looser than those on
`createDocument()`. A script whose promise never settles does keep the document
open. A browser *may* choose to define an "execution timeout" to shut down a
script that is taking too long in an offscreen document.

`reasons` and `justification` are required on every call, so the browser can
attribute the use to the user, extension stores can review it, and the browser
can apply the lifetime enforcer for the declared reasons.

### Additional Security Considerations

The auto-created document is subject to the extension's content security policy
for extension pages, like a packaged offscreen page.

## Alternatives

### Existing Workarounds

Package an HTML file, call `offscreen.createDocument()`, send the document a
message with `runtime.sendMessage()`, wait for the response, and call
`offscreen.closeDocument()`.

### Open Web API

Offscreen documents exist because extension service workers have no DOM. They
are an extension concept, and this method only makes them easier to use.

## Implementation Notes

Chrome plans to use
`chrome-extension://<extension-id>/_generated_offscreen_document.html` as the
generated document's URL. The browser serves it from memory, in the same way as
the generated background page.

Chrome plans to record which reasons are passed to `executeScript()` and how
long auto-created documents stay open, to inform any later enforcement.

In Chrome, each reason maps to a lifetime enforcer, and only audio playback has
one that closes documents today. For an auto-created document, audio playback
keeps its existing enforcer, and every reason without an enforcer of its own
gets the 5-second idle enforcer.

## Future Work

- The `offscreen.executeScript` method could take an optional `target` to run
  in a specific iframe of the document, or to choose a document if browsers
  support more than one offscreen document.
- The `offscreen.executeScript` method could take an optional `world` to run in
  an isolated world and avoid shared globals. In this proposal, the script runs
  in the document's main world.
- The `offscreen.executeScript` method could take a packaged HTML file to use
  for the auto-created document in place of the default empty page.
- The `offscreen.executeScript` method is forwards-compatible with returning
  one result per frame, because it returns an array.
