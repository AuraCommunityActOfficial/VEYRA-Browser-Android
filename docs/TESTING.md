# Testing Strategy

**Status: Test plan.** Adapt targets and commands when the Android Gradle project is available.

## Unit tests
- URL/search input normalization.
- Tab state transitions and restoration rules.
- Bookmark/history repository behavior.
- Download state transitions, cancellation, and retry rules.
- Entitlement parsing and failure handling.
- Private-session retention and cleanup.

## Integration tests
- Browser engine lifecycle and navigation callbacks.
- Process recreation and tab restoration.
- Android notification permission and download notifications.
- Storage destination and duplicate filename handling.
- Credential Manager/WebAuthn cancellation and errors.
- Backend authentication and payment verification using test credentials.

## UI tests
- Home, address bar, tabs, bookmarks, history, settings, dialogs.
- Accessibility labels, focus order, text scaling, and themes.
- Offline, slow network, empty, loading, and error states.

## Manual device matrix
Test supported Android versions, screen sizes, orientation changes, low-memory conditions, permission denial, and interrupted networks. Publish the supported matrix only after testing.

## Security-sensitive tests
- Untrusted downloads and misleading extensions.
- Path traversal and duplicate filenames.
- External intent validation.
- Private activity excluded from regular history.
- No credentials, tokens, or sensitive URLs in logs.
- Backend response tampering and client-side entitlement manipulation.

## Release gate
Do not publish until required tests pass, critical defects are resolved, signing is verified, and disclosures match the shipped build.
