# Download Manager Design

## Requirements
Each download should have a stable identifier and observable state:
- queued
- downloading
- paused (only if supported)
- completed
- failed
- cancelled

## User experience
Show filename, source host, progress when known, size when available, and a clear status. Keep progress visible in the app and use Android notifications when permission and platform behavior allow.

## Background execution
Choose an Android-supported background mechanism based on target SDK and requirements. Respect foreground-service restrictions and notification permission rules. Do not assume a download can run indefinitely without an appropriate platform mechanism.

## Resume behavior
Resume only when server support and stored response metadata make it safe. Otherwise offer retry from the beginning and explain the limitation.

## File safety
- Sanitize filenames.
- Prevent path traversal and accidental overwrite.
- Use scoped storage and content URIs.
- Handle low storage, network loss, redirects, and cancellation.
- Do not trust file extension as proof of file type.

## APK installation
After a user explicitly selects Install, pass the file through Android's supported package installer flow. Android confirmation and security checks must remain in control.
