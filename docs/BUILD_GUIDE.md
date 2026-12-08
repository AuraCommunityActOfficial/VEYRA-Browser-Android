# Android Build Guide

## Current status
The repository currently contains documentation only. There is no Gradle wrapper or Android application module in this initial scaffold, so an Android build cannot run yet.

## Planned setup
- Android Studio compatible with the selected Android Gradle Plugin.
- JDK version required by the pinned Gradle/AGP versions.
- Android SDK platform and build tools matching the project's configuration.
- Android device or emulator for runtime testing.

## Once app source is added
1. Clone the repository.
2. Open the project root in Android Studio.
3. Install the SDK components requested by Gradle.
4. Sync Gradle.
5. Run unit tests and assemble a debug build.
6. Test on a physical Android device.

Exact commands and version requirements must be added alongside the first working Gradle project. Do not guess or publish unverified version numbers.
