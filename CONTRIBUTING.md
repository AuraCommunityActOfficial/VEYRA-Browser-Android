# Contributing to VEYRA Browser

Thank you for your interest in VEYRA. Contributions should improve reliability, privacy, accessibility, security, or usability.

## Before starting
1. Read the README, roadmap, architecture notes, and Code of Conduct.
2. Search existing issues and pull requests.
3. Discuss substantial changes in an issue before implementation.
4. Never include secrets, personal data, private signing keys, or assets without permission.

## Pull requests
- Keep each change focused.
- Explain the problem, approach, and user-visible impact.
- Include screenshots for UI changes where useful.
- Add tests for behavior changes.
- Document permission, privacy, and security implications.
- Confirm build and test results when the Android project is available.

## Engineering guidelines
- Prefer clear, idiomatic Kotlin and immutable state.
- Separate UI state from browser-engine and persistence layers.
- Use structured concurrency.
- Handle cancellation, lifecycle changes, and errors explicitly.
- Do not log credentials, tokens, cookies, or sensitive browsing data.

## Feature proposals
Describe the user problem, proposed behavior, edge cases, permissions, privacy impact, and alternatives considered.
