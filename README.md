# Earntrack

Earntrack is a local-first Android finance tracker built with Kotlin, Jetpack Compose Material 3, Room, and a StateFlow-driven MVVM architecture. Entries and compressed photos stay on the device; the app has no account, cloud sync, tracking analytics, or network permission.

## Features

- Record earned income and purchases with editable dates, categories, notes, and optional photos.
- Capture through Android's camera intent or select images with the system Photo Picker.
- Review a period-based dashboard and Canvas analytics charts, or search and filter the history.
- Export and restore a ZIP backup through Android's Storage Access Framework.
- Add sample entries to try the dashboard and period views.

## Build

Open the project in Android Studio or build it with the Gradle wrapper. Use JDK 17+, Android SDK Platform 35, and Android Build Tools 35.0.0 or newer.

```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:testDebugUnitTest
```

The app's application ID is `com.earntrack.app`. Generated Room schema files are kept under `app/schemas/`.
