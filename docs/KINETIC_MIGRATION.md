# Kinetic Keyboard migration

## Upstream foundation

Kinetic Keyboard is being developed as a fork of [HeliBoard](https://github.com/HeliBorg/HeliBoard), which is itself based on AOSP / OpenBoard. Existing upstream source, copyright notices, license files, and third-party notices must be preserved. Changes to GPL-covered code remain subject to GPL-3.0 distribution requirements.

## Approved Android configuration

- Application ID: `com.kinetickeyboard.app`
- Minimum Android: API 31 (Android 12)
- Compile SDK: 36
- Target SDK: 36
- Java toolchain: 17
- Kotlin and Android Gradle Plugin versions remain aligned with the upstream fork for this first migration pass.
- The upstream Kotlin namespace remains `helium314.keyboard.latin` for now. The Android application ID is independent of the Kotlin namespace; changing all source packages is not required for the app identity migration.

## Build validation

GitHub Actions provides:
- Unit tests via `./gradlew --no-daemon testRunTestsUnitTest`
- Debug APK via `./gradlew --no-daemon assembleDebug`
- Downloadable workflow artifacts for the debug APK and test reports.

A green CI run proves that the configured CI tasks completed. It does not replace installation and real-device testing of the input method.

## Planned Kinetic work

1. Confirm the baseline build and test suite.
2. Complete app identity, icon, and user-facing rebranding while retaining upstream credits.
3. Audit permissions, optional integrations, and privacy-sensitive behavior.
4. Establish the Material You baseline, taking interaction and usability inspiration from Gboard and Samsung Keyboard without copying their proprietary assets.
5. Add Kinetic-specific features in small, tested increments.
