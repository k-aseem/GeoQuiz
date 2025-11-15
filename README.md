# GeoQuiz (Android)

**Project**: **Name**: `GeoQuiz` — a small Android quiz app that tests geographic knowledge with true/false (and/or multiple-choice) questions. This repository is an Android Studio project (Gradle-based) with an `app/` module.

**Features**:

- **Quiz Game**: Presents geography questions and tracks user answers.
- **Score Tracking**: Keeps score across a quiz session.
- **Simple UI**: Designed as a learning/example app for Android development.

**Requirements**:

- **Android Studio**: Recommended — latest stable release.
- **Java / Kotlin**: Project uses Kotlin (see `app/src` for source files).
- **Android SDK**: Install appropriate SDK platform(s) via Android Studio.
- **Gradle**: Uses the included Gradle wrapper (`./gradlew`).

**Getting Started**:

- Clone or open this folder in Android Studio: open the `GeoQuiz` directory and choose "Open".
- Ensure `local.properties` is set (Android SDK path). Android Studio usually creates this automatically when you open the project.

**Build & Run (command line)**:

```bash
# From project root
./gradlew assembleDebug          # build debug APK(s)
./gradlew installDebug           # build + install to a connected device/emulator
./gradlew test                    # run local unit tests (if present)
./gradlew connectedAndroidTest    # run instrumentation tests on a device/emulator
```

Or use Android Studio: press the green Run button or create a Run configuration for the `app` module.

**Project Structure**:

- `app/` : main Android app module (source code in `app/src/main/java` or `app/src/main/kotlin`, resources in `app/src/main/res`).
- `gradle/`, `gradlew`, `build.gradle.kts`, `settings.gradle.kts` : Gradle configuration and wrapper files.

**Testing**:

- Unit tests (JVM) can be run with `./gradlew test`.
- Instrumented tests (on device/emulator) use `./gradlew connectedAndroidTest`.

**Troubleshooting**:

- If Gradle fails to find the Android SDK, open Android Studio and point the SDK path in `Preferences → Appearance & Behaviour → System Settings → Android SDK`.
- If you see Kotlin/Gradle sync errors, try `File → Sync Project with Gradle Files` in Android Studio.
