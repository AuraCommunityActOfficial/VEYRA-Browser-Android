# Release and Distribution Guide

**Status: Release process template.** Replace placeholders with verified project configuration before publishing.

## Versioning
Use a consistent user-facing version name and monotonically increasing Android version code. Record user-visible changes in CHANGELOG.md. Never reuse a version code already uploaded to a distribution channel.

## Build types
- **Debug:** development and diagnostics; do not distribute as production.
- **Release:** optimized, signed with the approved release key, and tested.

## Signing-key handling
- Store keystores and passwords outside the repository.
- Use restricted GitHub Actions secrets or a secure signing system.
- Never print secrets in CI logs or upload them as artifacts.
- Keep a protected, encrypted backup and document key ownership.
- Never commit keystores or signing properties.

## Release checklist
- [ ] Confirm version name and version code.
- [ ] Review changelog and known issues.
- [ ] Run unit, integration, and UI tests.
- [ ] Verify release signing certificate and package identity.
- [ ] Inspect permissions, manifest, and bundled SDKs.
- [ ] Verify privacy policy and store declarations.
- [ ] Test install and upgrade behavior.
- [ ] Publish checksum and release notes.
- [ ] Monitor crash and security reports.

## GitHub Actions
Use least-privilege permissions, pinned third-party actions, protected environments for signing, and no hard-coded credentials. Document actual workflow filenames and artifact paths only after they exist.
