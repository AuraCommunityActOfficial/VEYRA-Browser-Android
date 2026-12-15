# Build and Release

## Current repository state
Check for Gradle settings, build files, wrapper scripts, and an Android app module before attempting a build. The documentation snapshot reviewed for this package did not include a verified buildable Android project.

## Development build
When the Android project is present:
1. Install the JDK and Android SDK versions specified by the project.
2. Clone the repository.
3. Open the project in Android Studio.
4. Sync Gradle.
5. Run tests.
6. Build and test a debug APK on a device or emulator.

## Production release
Use the approved signing key, protected CI secrets, a unique version code, and a tested artifact. Never commit keystores or passwords. Publish checksums and release notes with official downloads.

See [the repository release guide](../docs/RELEASE).
