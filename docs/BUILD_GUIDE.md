# Android Build Guide

## Current repository status
The reviewed repository snapshot contains documentation and does not include a verified Android application module or Gradle wrapper. An Android build cannot be run from this snapshot yet.

## Planned development setup
- Android Studio compatible with the selected Android Gradle Plugin.
- JDK version required by the pinned Gradle/AGP versions.
- Android SDK platform and build tools matching project configuration.
- Android device or emulator.

## Once Android source is added
1. Clone the repository.
2. Open the project root in Android Studio.
3. Install SDK components requested by Gradle.
4. Sync Gradle.
5. Run unit tests and assemble a debug build.
6. Test on a physical Android device.

Exact commands and version requirements must be added alongside the first working Gradle project. Do not guess version numbers.
