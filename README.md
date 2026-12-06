# Earntrack

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat&logo=jetpackcompose&logoColor=white)
![Material 3](https://img.shields.io/badge/Material%203-6750A4?style=flat&logo=materialdesign&logoColor=white)
![Room DB](https://img.shields.io/badge/Room%20DB-3DDC84?style=flat&logo=android&logoColor=white)
![Android API 35](https://img.shields.io/badge/Android%20SDK-API%2035-3DDC84?style=flat&logo=android&logoColor=white)

**Earntrack** is a local-first, privacy-focused Android personal finance tracker built with **Kotlin**, **Jetpack Compose (Material 3)**, **Room**, and a **StateFlow-driven MVVM** architecture. All financial entries and compressed receipt/item photos stay strictly on your device—requiring no user account, cloud sync, tracking analytics, or internet permissions.

---

## Features

- **Income & Expense Logging:** Record earned income and purchases with editable dates, categories, notes, and optional photo attachments.
- **Native Media Integration:** Capture receipts directly through Android's Camera intent or attach existing images via the system **Photo Picker**.
- **Dashboard & Visual Analytics:** Track spending and earnings across custom periods with interactive **Compose Canvas** analytics charts, plus fast history search and filtering.
- **Portable ZIP Backups:** Export and restore complete database and photo archives safely through Android's **Storage Access Framework (SAF)**.
- **Demo Sample Data:** Populate sample entries with one tap to preview the dashboard, charts, and period views immediately.....

---

## Privacy & Architecture

- **100% Offline & Local:** Declares zero network permissions; all Room database records and compressed media remain private on local storage.
- **Modern Android Stack:** Built around unidirectional data flow using Kotlin Coroutines, `StateFlow`, MVVM ViewModels, and Room schema migrations (tracked under `app/schemas/`).

---

## Getting Started

### Prerequisites

- **JDK 17** or newer
- **Android SDK Platform 35**
- **Android Build Tools 35.0.0** or newer

  ## Screenshots

| | | | |
| :---: | :---: | :---: | :---: |
| <img width="200" alt="EARN" src="https://github.com/user-attachments/assets/0fbc077c-7cb9-474c-b214-50f4af20fc97" /> | <img width="200" alt="EARN1" src="https://github.com/user-attachments/assets/6aab024b-5da7-43e7-8153-2f3e38fa4d51" /> | <img width="200" alt="EARN2" src="https://github.com/user-attachments/assets/826413a5-7aff-4476-827a-8abdedbfdd10" /> | <img width="200" alt="EARN3" src="https://github.com/user-attachments/assets/125166bd-cc87-4388-9d14-a2c84081a0a6" /> |

### Build and Test

Open the project in **Android Studio**, or build and run unit tests from the project root using the Gradle wrapper:

**Windows (PowerShell):**
```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:testDebugUnitTest



