# Passkey / WebAuthn Support

## Goal
Support websites' WebAuthn/passkey flows through APIs supported by the selected GeckoView and Android versions.

## Design requirements
- Verify the exact GeckoView WebAuthn support and integration surface before implementation.
- Use Android Credential Manager or other supported platform APIs where the browser integration requires them.
- Keep activity/result handling lifecycle-safe.
- Treat user cancellation as a normal result.
- Handle no credential provider, unsupported authenticator, timeout, origin mismatch, and network failure.
- Never store passkey private keys in app preferences or logs.

## Crash-prevention checklist
- Do not retain stale Activity references.
- Do not launch credential UI from a destroyed Activity.
- Avoid duplicate launches after recomposition or repeated callbacks.
- Make callbacks idempotent and handle cancellation.
- Test process recreation, rotation, background/foreground transitions, and multiple tabs.
- Log sanitized error categories, never credential payloads.

## Release gate
Passkey support must not be advertised as supported until real-device tests pass against multiple WebAuthn websites and supported Android versions.
