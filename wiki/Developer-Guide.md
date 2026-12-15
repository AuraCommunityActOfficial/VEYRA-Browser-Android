# Developer Guide

## Project principles
- Separate browser UI, application state, engine integration, and persistence.
- Treat website content and downloaded files as untrusted.
- Use structured concurrency and lifecycle-aware state.
- Minimize permissions and sensitive data collection.
- Never commit secrets, signing keys, or production credentials.

## Technology direction
The project documentation identifies Kotlin and Mozilla GeckoView as the intended Android direction. Confirm exact libraries and versions in build configuration.

## Engineering documents
- [Architecture](../docs/ARCHITECTURE)
- [Feature catalogue](../docs/FEATURES)
- [Testing strategy](../docs/TESTING)
- [Security model](../docs/SECURITY_MODEL)
- [Privacy data map](../docs/PRIVACY_DATA_MAP)

Discuss substantial work in an issue first. Keep pull requests focused, include tests, and explain privacy or permission implications.
