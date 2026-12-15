# Feature Catalogue

This catalogue describes intended scope, not guaranteed availability in a current build.

## Core browsing
| Capability | Target behavior | Status |
|---|---|---|
| Address/search bar | Open URLs and submit searches | Planned / verify source |
| GeckoView engine | Render web content on Android | Planned / verify source |
| Tabs | Create, switch, and close tabs | Planned / verify source |
| Home page | Shortcuts and recently visited sites | Planned / verify source |
| Favicons | Per-site icons with fallback | Planned / verify source |
| Bookmarks | Save, open, edit, and remove pages | Planned / verify source |
| History | Review and clear regular history | Planned / verify source |
| Private browsing | Separate private session and retention | Planned / verify source |

## Privacy and safety
- Clear browsing data using understandable controls.
- Request website permissions only when needed.
- Provide per-site permission controls.
- Disclose content-blocking filter sources and update behavior.
- Do not describe private browsing as anonymity.
- Never silently change Android device-wide Private DNS settings.

## Downloads
- Display queued, active, completed, and failed downloads.
- Show progress and allow cancellation where supported.
- Resume only when server and platform behavior support it.
- Validate destination paths and handle duplicate filenames safely.
- Hand APK files to Android's installer; do not bypass confirmation or security checks.

## Accounts and passkeys
- Distinguish browser account sign-in from website sign-in.
- Use supported Android credential APIs and WebAuthn flows.
- Handle cancellation, timeouts, and unavailable authenticators.
- Do not store passkey private keys in application preferences.

## Premium services
If subscriptions or payments are offered, disclose pricing, renewal, cancellation, and entitlement rules. Payment verification must occur on a trusted backend.
