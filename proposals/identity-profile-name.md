# Proposal: Expose Profile Name in `identity.getProfileUserInfo`

**Summary**

Extend `identity.getProfileUserInfo()` with a `profileName` property that returns the user-visible display name of the current browser profile so extensions installed across multiple profiles can identify which profile an instance belongs to.

**Document Metadata**

**Author:** @zing777 (Luke Xing)

**Sponsoring Browser:** Google Chrome

**Contributors:** Devlin Cronin, Tim Judkins, Oliver Dunk

**Created:** 2026-12-10

**Related Issues:** https://github.com/w3c/webextensions/issues/1224, https://crbug.com/595696295

## Motivation

### Objective

Browser users frequently separate work, personal, and test environments across multiple browser profiles. When the same extension is installed in more than one profile, each profile runs its own isolated extension instance, yet no stable extension API exposes the browser profile's user-visible name (for example, `"Work"`, `"Personal"`, or `"Person 1"`). Today `identity.getProfileUserInfo()` only returns `{email, id}` for a signed-in primary account—returning empty strings for unsigned or non-sync profiles and never exposing the profile label shown in the browser UI.

Adding `profileName` to `identity.ProfileUserInfo` lets multi-profile extensions identify their profile with minimal API surface.

#### Use Cases

* **Browser-agent and automation extensions:** Agent extensions (e.g., Claude in Chrome, ChatGPT Chrome Extension, and similar Native Messaging / MCP bridges) connect multiple open browser profiles to one local CLI or desktop app. The host needs to display or route actions to a specific profile by the name the user recognizes in the browser UI.
* **Multi-profile companion apps:** Password managers, enterprise SSO helpers, and developer tools bridging to a local native host need to distinguish connections from different browser profiles in UI pickers, logs, and routing tables.
* **Profile-aware extension UI and diagnostics:** Extensions installed across multiple profiles cannot show the active profile name in their own popup, options page, or diagnostic logs when the profile is unsigned or uses a custom label.

### Known Consumers

Multi-profile browser-agent extensions using Native Messaging (such as browser-automation extensions and local-host agent bridges) and companion developer tools.

## Specification

### Schema

This proposal adds a single `profileName` property to the existing `identity.ProfileUserInfo` dictionary. No new method is introduced.

```ts
namespace identity {
  enum AccountStatus {
    SYNC = "SYNC",
    ANY = "ANY",
  }

  interface ProfileDetails {
    accountStatus?: AccountStatus;
  }

  interface ProfileUserInfo {
    /**
     * An email address for the user account signed into the current profile.
     * Empty if the user is not signed in or the `identity.email` manifest
     * permission is not specified.
     */
    email: string;

    /**
     * A unique identifier for the account. Empty if the user is not signed in
     * or the `identity.email` manifest permission is not specified.
     */
    id: string;

    /**
     * NEW: The user-visible display name of the current browser profile (for
     * example, "Work", "Person 1", or "Alex (Work)"). Populated even when the
     * profile is not signed in or Sync is disabled. Empty if the required
     * permission is not granted, the browser does not support named profiles,
     * or no profile name is available.
     */
    profileName: string;
  }

  function getProfileUserInfo(
    details?: ProfileDetails
  ): Promise<ProfileUserInfo>;
}
```

### Behavior

* **Value returned:** Returns the browser's user-visible display name for the current profile. In Chrome, this comes from `ProfileAttributesEntry::GetName()`, matching the profile switcher / avatar menu (local profile name, GAIA display name, or `"GAIA (Local)"` when disambiguated).
* **Unsigned and non-sync profiles:** Unlike `email` and `id`, `profileName` is populated even when the profile is not signed in or Sync is disabled, independent of `ProfileDetails.accountStatus`.
* **Incognito / off-the-record:** Unchanged from existing `identity.getProfileUserInfo()` behavior—calls from off-the-record contexts continue to reject with an error.
* **Uniqueness and renames:** Profile display names are not guaranteed to be unique (users can give two profiles the same label or rename a profile at any time). Extensions requiring a strictly unique, rename-stable identifier can store a random UUID in per-profile `storage.local` and pair it with `profileName`.
* **Browsers / platforms without named profiles:** Browsers that do not support multiple named profiles (or where no display name is available, e.g., Guest sessions) return `""`.
* **ChromeOS:** On ChromeOS, where profiles are tied to OS login without a profile switcher, `ProfileAttributesEntry::GetName()` resolves to the signed-in user's GAIA display name (or a placeholder if unsigned/unfetched, and `""` in Guest mode). Open question for review: whether ChromeOS should return that display name or `""`.

### New Permissions

Because `identity` alone has no visible install warning in Chrome while `profileName` can contain PII (a user-chosen label or the user's account display name), we propose one of:

| Permission | Suggested Warning | Notes |
| ---------- | ----------------- | ----- |
| Existing `identity.email` (prototype default) | Existing: `"Know your email address"` | Reuses an existing warning-bearing permission with no new manifest surface; forces extensions that only want a profile label to also request email access. |
| New `identity.profile` (alternative) | `"Know the name of your browser profile"` | Cleanly separates profile-name access from email access with a tailored install warning, at the cost of adding a new sub-permission. |

### Manifest File Changes

None beyond declaring the required permission (`"identity"` plus `"identity.email"` or `"identity.profile"`).

## Security and Privacy

### Exposed Sensitive Data

`profileName` exposes the current profile's display label, which may contain:

* A user-chosen label (e.g., `"Work"`, `"Personal"`, `"Client A"`).
* The user's account display name when signed into the browser without an overriding local name.
* An enterprise-configured profile label on managed devices.

The API does not expose the list of other profiles on the machine—only the name of the extension's own profile. Note that when two profiles on the same machine share an account display name, Chrome disambiguates the label as `"Name (Person 1)"` (`ProfileAttributesEntry::ShouldShowProfileLocalName`), which subtly reveals that another profile with the same account display name exists.

### Abuse Mitigations

* **Scoped to current profile:** An extension can only read the name of the profile it is already installed and running in, never enumerate other profiles.
* **Permission-gated with install warning:** Access requires an explicit manifest permission with a user-visible install warning (`identity.email` or a dedicated `identity.profile` sub-permission).
* **Blocked in incognito:** Off-the-record contexts continue to reject `identity.getProfileUserInfo()`.

### Additional Security Considerations

In Chromium, the lookup runs in the browser process inside `IdentityGetProfileUserInfoFunction::Run()` using `ProfileAttributesStorage` for the calling `BrowserContext`'s `Profile`. No renderer-supplied input indexes profiles and no disk I/O occurs on the calling path.

## Alternatives

### Existing Workarounds

* **`identity.getProfileUserInfo()` today:** Only returns `{email, id}` when signed in (with Sync enabled by default). Unsigned profiles return empty strings, and signed-in profiles still don't expose custom profile labels.
* **`chrome.processes`:** Exposes `Process.profile`, but is restricted to the dev channel and an internal allowlist.
* **Native Messaging launch args:** Standard native messaging hosts do not receive the profile name on launch.
* **Manual per-profile nicknames:** Asking users to manually enter a nickname in each profile's extension settings duplicates the browser's profile name and drifts on renames.

### Considered API Shapes

* **Separate `identity.getProfileInfo()` method:** Initially prototyped in [crrev.com/c/8872663](https://chromium-review.googlesource.com/c/chromium/src/+/8872663); folded into `identity.getProfileUserInfo()` to avoid two confusingly similar methods and to drop on-disk directory exposure.
* **Adding `profileName` to `windows.Window`:** `windows` requires no permission, raising higher privacy/fingerprinting concerns than gating under `identity`.

### Open Web API

This does not belong on the open web. Exposing browser profile names to websites would create a cross-site fingerprinting vector and leak user-chosen labels or account names to untrusted origins.

## Implementation Notes

In Chromium, `IdentityGetProfileUserInfoFunction` (`chrome/browser/extensions/api/identity/identity_get_profile_user_info_function.cc`) reads `ProfileAttributesStorage::GetProfileAttributesWithPath(profile->GetOriginalProfile()->GetPath())` and populates `profile_user_info.profile_name` from `entry->GetName()`. Prototype CL: https://chromium-review.googlesource.com/c/chromium/src/+/8872663.

## Future Work

* Optional event notification if a user renames the active profile while an extension service worker is running.
* Evaluating whether a browser-scoped opaque profile identifier is ever needed if `storage.local` UUIDs prove insufficient.
