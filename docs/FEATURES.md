# Feature Requirements

All items below are planned requirements until implemented and tested.

## Home and navigation
- Search/address field accepts URLs and search terms.
- Show loading, offline, invalid URL, and page error states.
- Shortcuts show real site icons and readable labels.
- Recently visited items show title, domain, and favicon.
- Favicon updates when site metadata changes and uses a safe fallback when unavailable.

## Tabs
- Create, switch, close, and restore tabs.
- Display tab count and page identity.
- Define private-tab isolation and clear visual distinction.

## Bookmarks and history
- Add, edit, remove, and open bookmarks.
- Search and clear history.
- Private sessions must not enter normal history.

## Privacy and site controls
- Explain tracker/content blocking scope and limitations.
- Provide global and per-site controls where technically supported.
- Request camera, microphone, location, and notification access only when a website feature needs them.

## Downloads
- Show item name, source host, progress, state, and destination.
- Support pause/resume only when technically supported by the server and downloader.
- Provide cancel, retry, open, share, and delete actions.
- APK installation must launch Android's system package installer and require user confirmation.

## Passkeys
- Support WebAuthn flows through supported Android/browser APIs.
- Handle cancellation, missing providers, unsupported requests, process recreation, and activity lifecycle changes without crashing.
