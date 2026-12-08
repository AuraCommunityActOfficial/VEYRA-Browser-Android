# Contributing to VEYRA Browser

Thank you for your interest in VEYRA. Contributions should improve reliability, privacy, accessibility, security, or usability.

## Before starting
1. Read the README, roadmap, architecture notes, and Code of Conduct.
2. Search existing issues and pull requests.
3. For substantial changes, open an issue first to agree on scope.
4. Do not include secrets, personal data, private signing keys, or copyrighted assets without permission.

## Pull requests
- Keep each PR focused and reasonably small.
- Explain the problem, the approach, and user-visible impact.
- Include screenshots for UI changes where useful.
- Add tests for behavior changes.
- Document permission, privacy, and security implications.
- Confirm the project builds and tests pass once the Android build is available.

## Kotlin guidelines
- Prefer clear, idiomatic Kotlin and immutable state.
- Keep UI state separate from browser-engine and persistence layers.
- Use structured concurrency; avoid unmanaged background threads.
- Handle cancellation, lifecycle changes, and errors explicitly.
- Avoid logging URLs, credentials, tokens, or sensitive browsing data.

## Feature proposals
Describe the user problem, proposed behavior, edge cases, permissions, privacy impact, and alternatives considered.
