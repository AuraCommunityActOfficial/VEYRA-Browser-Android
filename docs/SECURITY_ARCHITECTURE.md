# Security Architecture

## Threat-aware design
Treat websites, downloaded files, redirects, intents, and externally supplied metadata as untrusted.

## Browser engine
- Use GeckoView's supported security defaults.
- Do not enable unsafe mixed content or bypass TLS errors by default.
- Keep JavaScript/native bridges minimal and narrowly scoped.
- Validate external navigation and intent destinations.

## Storage
- Store only required browsing data.
- Apply private-session isolation.
- Avoid logging full URLs, query strings, cookies, credentials, or tokens.
- Protect sensitive local data with Android platform security mechanisms where appropriate.

## Downloads
- Sanitize display names and prevent path traversal.
- Write to app-controlled temporary files before finalizing.
- Verify file state and MIME/type hints; never trust extension alone.
- Do not auto-install APKs.

## Passkeys
- Delegate credential operations to supported platform/browser APIs.
- Never export or persist private key material in app storage.
- Handle cancellation and provider errors as normal outcomes, not fatal exceptions.

## Private DNS and content blocking
The app must not silently change Android's global Private DNS setting. An in-app content blocker is a separate feature and must document which traffic it can actually inspect or filter. Avoid claims of complete device-wide blocking.
