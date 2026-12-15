# Architecture Overview

**Status: Proposed architecture.** Confirm each component against the Android source before treating it as implemented.

## Product boundary
VEYRA is an Android browser. It coordinates web content rendering, user-facing browsing controls, local browser data, Android platform capabilities, and optional remote services.

## Proposed layers
1. **Presentation:** Android UI, navigation, address/search input, tabs, settings, dialogs, accessibility.
2. **Application/domain:** browser commands, tab/session coordination, download orchestration, bookmark/history use cases.
3. **Browser engine adapter:** GeckoView integration, engine lifecycle, navigation callbacks, permissions, session configuration.
4. **Data:** local persistence for bookmarks, history, preferences, and explicitly retained browser data.
5. **Platform integration:** Android notifications, storage, package installer hand-off, credential APIs, lifecycle.
6. **Remote integrations:** authentication, payment, or other APIs only where enabled and documented.

## Core boundaries
- UI code should not own long-lived engine resources.
- Engine callbacks should be translated into stable application state.
- Tab identity and engine session identity must remain associated.
- Private sessions need a deliberate isolation and cleanup policy.
- Privileged service credentials must never be embedded in the APK.
- Failure of an optional remote service should not break ordinary browsing.

## Data ownership principles
| Data | Expected owner | Policy |
|---|---|---|
| Tabs and navigation state | Session coordinator | Restore according to user settings |
| Bookmarks | Local data layer | User-controlled persistence and deletion |
| History | Local data layer | Clear-history controls; exclude private activity |
| Site permissions | Engine/platform adapter | Per-origin controls and revocation |
| Downloads | Download manager/platform storage | Disclose destination and retention |
| Auth tokens | Approved credential storage | Never log plaintext tokens |
| Payment entitlements | Verified backend | Never trust client-only flags |

## Navigation lifecycle
1. User enters a URL or search query.
2. Input is normalized and validated.
3. The destination is resolved.
4. The active engine session loads the destination.
5. Progress, title, URL, security state, and errors update the UI.
6. Navigation state is persisted only according to retention settings.

## Failure handling
Handle network errors, invalid URLs, engine failures, process recreation, permission denial, download failures, credential cancellation, and unavailable backend services explicitly.

Record major design choices as decision records with context, decision, alternatives, and consequences.
