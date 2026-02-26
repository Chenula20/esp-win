# AGENTS.md

## Cursor Cloud specific instructions

### Repository state

This repository (`esp-win`) is an Android/Gradle project scaffold. The `.gitignore` is configured for Android Studio, Gradle, keystores, and Firebase (`google-services.json`).

### Environment

- **JDK 21** is pre-installed in the cloud VM.
- **Gradle** is not globally installed; Android projects typically use the Gradle wrapper (`gradlew`), which will be committed with the project source.
- **Android SDK** is not installed in the cloud VM. Android builds require the SDK command-line tools or Android Studio. If source code is added, the SDK will need to be installed (see [Android CLI tools](https://developer.android.com/studio#command-line-tools-only)).

### Notes

- There is currently no source code, no `build.gradle`, and no `gradlew` wrapper. Until those are added, there is nothing to build, lint, test, or run.
- When Android source code is added, the standard development workflow will be:
  - `./gradlew assembleDebug` to build
  - `./gradlew lint` to lint
  - `./gradlew test` to run unit tests
  - An Android emulator or device is required for instrumented/E2E tests.
