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

<img width="720" height="1600" alt="EARN2" src="https://github.com/user-attachments/assets/826413a5-7aff-4476-827a-8abdedbfdd10" />
<img width="720" height="1600" alt="EARN3" src="https://github.com/user-attachments/assets/125166bd-cc87-4388-9d14-a2c84081a0a6" />
<img width="720" height="1600" alt="EARN" src="https://github.com/user-attachments/assets/0fbc077c-7cb9-474c-b214-50f4af20fc97" />
<img width="720" height="1600" alt="EARN1" src="https://github.com/user-attachments/assets/6aab024b-5da7-43e7-8153-2f3e38fa4d51" />

