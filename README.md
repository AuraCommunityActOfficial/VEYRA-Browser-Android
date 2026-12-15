# VEYRA Browser

**Fast. Smart. Private.**  
An Android browser project by **Aura Community ACT**.

VEYRA aims to combine modern web compatibility, a focused browsing experience, practical privacy controls, and dependable download handling.

> **Project status:** This repository snapshot is documentation-first. Feature descriptions and architecture notes are plans unless verified in source code and a published release. Do not treat this documentation as proof that a feature is already shipped.

## Project information
- Product: VEYRA Browser
- Platform: Android
- Publisher: Aura Community ACT
- Website: https://veyra.auracommunityact.me/
- Repository: https://github.com/AuraCommunityActOfficial/VEYRA-Browser-Android

## Documentation
- [Documentation index](docs/README.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Features](docs/FEATURES.md)
- [Build guide](docs/BUILD_GUIDE.md)
- [Testing](docs/TESTING.md)
- [Release guide](docs/RELEASE.md)
- [Security model](docs/SECURITY_MODEL.md)
- [Privacy data map](docs/PRIVACY_DATA_MAP.md)
- [FAQ](docs/FAQ.md)
- [Roadmap](ROADMAP.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)

GitHub Wiki-ready pages are included in the `wiki/` directory. Publish them to the repository's separate Wiki when ready.

## Technology direction
The documented Android direction includes Kotlin and Mozilla GeckoView. Confirm actual dependencies, versions, SDK levels, and build requirements against the Android source and Gradle configuration when present.

## Product principles
- Treat remote web content and downloaded files as untrusted.
- Request permissions only when a user-visible feature needs them.
- Keep private browsing limitations transparent.
- Never silently change Android device-wide settings.
- Never bypass Android's package installer or security confirmations.
- Keep API secrets and signing credentials out of source control.

## Repository status
The repository snapshot reviewed for this documentation does not contain a verified, buildable Android application module or Gradle wrapper. See [Build Guide](docs/BUILD_GUIDE.md).

## Contributing
Read [CONTRIBUTING.md](CONTRIBUTING.md), follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and use the issue and pull-request templates in `.github/`.

## License
The repository includes a proprietary license notice. Review [LICENSE.md](LICENSE.md) before reusing project material. Third-party components remain subject to their own licenses.
