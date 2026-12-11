# VEYRA Browser - Fast, Smart & Private

**A privacy-focused Android browser by Aura Community ACT.**

VEYRA aims to combine a clean browsing experience, practical privacy controls, dependable downloads, and modern web compatibility.

> **Status:** Documentation and project-planning scaffold. Features described here are planned unless explicitly marked implemented in the source code.

## Project goals
- Build an intuitive Android browser using Kotlin, Jetpack Compose, and Mozilla GeckoView.
- Provide tabs, private browsing, bookmarks, history, shortcuts, and real website favicons.
- Make privacy controls transparent and user-controlled.
- Provide a download manager with progress, notifications, and safe file handling.
- Integrate WebAuthn/passkeys with robust lifecycle and error handling.

## Planned technology
| Area | Planned choice |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Material 3 |
| Browser engine | Mozilla GeckoView |
| Build | Gradle / Android Gradle Plugin |
| Async | Kotlin Coroutines and Flow |
| Preferences | DataStore |
| Local data | Room |
| Credentials | Android Credential Manager / WebAuthn integration |
| CI | GitHub Actions |

Dependency versions, SDK levels, and JDK requirements must be pinned when the Android app module is added.

## Planned features
- Search/address bar, home screen, shortcuts, recently visited sites.
- Real favicons and website titles.
- Tab management and private sessions.
- Bookmarks, history, themes, and settings.
- Content blocking and privacy controls.
- Download manager with progress, Android notifications, cancellation, and supported resume behavior.
- APK hand-off to Android's system package installer.
- Passkey/WebAuthn support and graceful error handling.

See [ROADMAP.md](ROADMAP.md) and the [engineering documentation](docs/).

## Repository status
This initial package contains project documentation and GitHub collaboration templates. It does **not** contain a functioning Android app, Gradle wrapper, or release APK yet.

## Getting started
When the Android source is added:
1. Install Android Studio and the JDK required by the Gradle configuration.
2. Clone this repository and open its root in Android Studio.
3. Allow Gradle sync to finish.
4. Build and run on an emulator or Android device.

See [docs/BUILD_GUIDE.md](docs/BUILD_GUIDE.md) for the planned build setup.

## Privacy principles
- Request only permissions needed for a user-visible feature.
- Explain privacy-sensitive behavior before enabling it.
- Never silently change Android's device-wide Private DNS setting.
- Never bypass Android's APK installation confirmation.
- Never store passkey private keys or plaintext passwords in app preferences.

## Contributing
Read [CONTRIBUTING.md](CONTRIBUTING.md), follow the Code of Conduct, and use the issue/PR templates.

## Links
- Organization: https://github.com/AuraCommunityACTOfficial
- Website: https://veyra.auracommunityact.me/
- Android repository: https://github.com/AuraCommunityACTOfficial/VEYRA-Browser-Android

## License
This project is designated **proprietary**. See [LICENSE.md](LICENSE.md).
