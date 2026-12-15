# Security Model

## Objectives
Protect browser data, preserve Android security boundaries, minimize sensitive data exposure, and fail safely when websites, downloads, credential providers, or remote services behave unexpectedly.

## Browser content
- Treat remote web content as untrusted.
- Keep engine security features enabled.
- Do not expose privileged app interfaces to arbitrary web origins.
- Validate external intents and deep links.
- Avoid logging full URLs that may contain tokens or personal information.

## Downloads and APK files
- Treat downloaded files as untrusted.
- Use scoped storage and platform APIs.
- Prevent path traversal and unsafe filename handling.
- A successful download does not prove a file is safe.
- Use Android's package installer and respect user confirmation.

## Authentication and payments
- Use platform credential APIs where appropriate.
- Keep tokens out of logs, analytics, crash reports, and plain preferences.
- Verify identity tokens and payment events on a trusted backend.
- Never trust client-only entitlement flags.
- Keep test and live payment environments separate.

## Private browsing
Private browsing is a local retention mode, not a network anonymity service. It cannot prevent websites, network operators, DNS resolvers, employers, schools, or internet providers from observing activity.

Follow the reporting process in the repository SECURITY.md.
