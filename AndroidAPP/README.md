## MediLink — On-device AI Health Assistant (Android)

Modern Android app that scans medical prescriptions with on-device OCR, parses medicines using a
local LLM (no cloud required), checks drug interactions, and creates dosage reminders. Built with
Jetpack Compose, Kotlin, Firebase Auth/Firestore, and the RunAnywhere SDK (llama.cpp).

> **Source availability:** This upload contains this reference document only. The Android source
> project, local SDK archives, and the referenced download archive were not included in the supplied
> files, so the Android app cannot be built from this repository.

---

### Badges

- **Android**: minSdk 24 · target/compileSdk 36 · Java 17 · Kotlin 1.9.x
- **UI**: Jetpack Compose · Material3
- **AI**: RunAnywhere SDK (llama.cpp) · On‑device ML Kit OCR
- **Cloud**: Firebase Auth · Firestore · FCM · Analytics

---

### Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Local setup](#local-setup)
    - [Build and run](#build-and-run)
    - [Environment and keys](#environment-and-keys)
- [Usage Guide](#usage-guide)
- [AI Models (RunAnywhere)](#ai-models-runanywhere)
- [Permissions](#permissions)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

### Overview

MediLink helps users turn photos of prescriptions into structured medicine schedules. It performs
OCR on device with ML Kit, validates the text, extracts medicines via a local LLM model using the
RunAnywhere SDK, checks for drug interactions, and creates reminders with notifications and exact
alarms.

Relevant entry points:

- `app/src/main/java/com/runanywhere/startup_hackathon20/MainActivity.kt` — app shell, navigation
  and bottom bar
- `app/src/main/java/com/runanywhere/startup_hackathon20/ui/ScanRxScreen.kt` — capture/upload image,
  OCR + AI parsing flow
- `app/src/main/java/com/runanywhere/startup_hackathon20/util/OCRHelper.kt` — ML Kit OCR, heuristic
  validation, LLM parsing, fallbacks
- `app/src/main/java/com/runanywhere/startup_hackathon20/viewmodel/MainViewModel.kt` — app state,
  reminders, interactions
- `app/src/main/java/com/runanywhere/startup_hackathon20/MyApplication.kt` — SDK init, LLM model
  registration

---

### Key Features

- **On-device OCR**: ML Kit Text Recognition extracts text from photos securely offline
- **Local LLM parsing**: RunAnywhere SDK + llama.cpp parses medicine name/dosage/frequency
- **Drug interaction checks**: Warns when risky combinations detected
- **Structured output**: Normalized `Medicine` models displayed and stored
- **Reminders**: Creates scheduled notifications (exact alarms when available)
- **Authentication**: Firebase Auth; user data in Firestore
- **Compose UI**: Material You theming, responsive design

---

### Architecture

- **UI Layer (Jetpack Compose)**: Screens under `ui/` render state and trigger actions
- **ViewModels**: `MainViewModel`, `AuthViewModel`, `ChatViewModel` expose state via Flows
- **AI/ML**: `OCRHelper` (ML Kit) and `ModelManager`/RunAnywhere for LLM calls
- **Data**: Firestore via `FirebaseRepository`, Jetpack DataStore for preferences
- **Workers**: WorkManager for reminders (`ReminderWorker`) and background tasks

Key data models: `Medicine`, `Reminder`, `PrescriptionScanResult`, `AIModelInfo` in
`model/Models.kt`.

---

### Tech Stack

- Kotlin, Coroutines, Flow
- Jetpack Compose (Material3)
- ML Kit Text Recognition (`com.google.mlkit:text-recognition`)
- RunAnywhere SDK (local AARs + llama.cpp provider)
- Firebase (Auth, Firestore, Messaging, Analytics, Storage)
- WorkManager, DataStore
- Ktor, OkHttp, Retrofit, Gson (network stack used by SDK/integrations)

See `app/build.gradle.kts` for exact versions.

---

### Project Structure

```
app/
  src/main/java/com/runanywhere/startup_hackathon20/
    ai/                   # Drug interactions, model manager, symptom checker
    components/           # Reusable Compose components
    data/                 # FirebaseRepository, DataStoreManager
    model/                # Data classes (Medicine, Reminder, ...)
    network/              # API service abstractions (if used)
    ui/                   # Compose screens (ScanRx, Reminders, Profile, ...)
    util/                 # Helpers (OCRHelper, Notification, Permissions, ...)
    worker/               # WorkManager workers
    MainActivity.kt
    MyApplication.kt
  libs/                   # RunAnywhere SDK AARs
  build.gradle.kts        # App module Gradle
```

---

### Getting Started

#### Prerequisites

- Android Studio (Giraffe/Koala or newer)
- Android SDK 36, Build Tools updated
- JDK 17
- A physical Android device with ARM64 is strongly recommended for on-device LLM. Emulators may not
  support the included llama.cpp binaries.

#### Local setup

1) Clone the repo and open in Android Studio.

2) Ensure local AARs exist under `app/libs/`:
    - `RunAnywhereKotlinSDK-release.aar`
    - `runanywhere-llm-llamacpp-release.aar`

3) Firebase configuration:
    - Place your `google-services.json` under `app/` (a sample may already be present). If you use
      your own Firebase project, replace with your file and enable Auth/Firestore/FCM as needed.

4) API keys (optional):
    - Add to `local.properties`:

```properties
RAPIDAPI_KEY=your_rapidapi_key_here
```

#### Build and run

From Android Studio: Build > Make Project, then Run.

From terminal (Windows PowerShell):

```bash
./gradlew.bat clean assembleDebug
```

Install and run on device:

```bash
./gradlew.bat installDebug
```

---

### Environment and keys

- `local.properties` is read in `app/build.gradle.kts` to inject `BuildConfig.RAPIDAPI_KEY`.
- Firebase services use `google-services.json` and the Gradle plugin
  `com.google.gms.google-services`.
- RunAnywhere SDK does not require an external API key for local models in this setup (
  `apiKey = "dev"` in `MyApplication`).

---

### Usage Guide

1) Sign up or log in (Firebase Auth)
2) Go to the "Scan Rx" tab
3) Tap "Capture Photo" or "Upload Image" and select a clear prescription image
4) The app will:
    - Extract text on-device (ML Kit)
    - Validate that it looks like a prescription (heuristic)
    - Parse medicines locally with an LLM
    - Display structured medicines, and let you create reminders
5) Optionally review the raw OCR text and any interaction warnings

Screens to explore:

- Dashboard, Scan Rx, Symptoms, Reminders, Profile
- AI Assistant floating button (bottom sheet)

---

### AI Models (RunAnywhere)

`MyApplication.kt` registers several models hosted on Hugging Face via `addModelFromURL(...)`. On
first use, the SDK will download models to device storage. Estimated sizes:

- Qwen3 0.6B Q4_K_M (~484MB)
- TinyLlama 1.1B Chat Q4 (~669MB)
- Llama 3.2 1B Q4_K_M (~700MB)
- Qwen2.5 1.5B Q4_K_M (~900MB)
- Phi‑3 Mini 3.8B Q4 (~2.2GB)

Notes:

- Prefer Wi‑Fi and sufficient free storage
- First response may be slower due to model load
- ARM64 device recommended for llama.cpp runtime in the included AAR

Key files:

- `ai/ModelManager.kt` — wraps generation, model selection and prompts
- `util/OCRHelper.kt` — builds prompts and parses JSON output to `Medicine`

---

### Permissions

Declared in `AndroidManifest.xml`:

- Camera, Read/Write external storage (scoped by SDK levels)
- Internet/Network state
- Notifications (Android 13+)
- Wake lock, Exact alarms (for reminders)
- Location (for AQI/health context features if used)

Runtime permission flow is handled in `ScanRxScreen.kt` for Camera.

---

### Troubleshooting

- Model download stuck or slow
    - Ensure stable Wi‑Fi and free storage; relaunch app
    - Check logs from `MyApplication` for RunAnywhere init status

- Emulator crashes on AI tasks
    - Use a physical ARM64 device; included llama.cpp binaries target ARM

- OCR returns empty text
    - Ensure good lighting and focus; try a higher‑resolution photo

- Firebase errors (Auth/Firestore)
    - Replace `google-services.json` with your project file and re‑sync Gradle

- Notifications/reminders not firing
    - Verify POST_NOTIFICATIONS permission (Android 13+)
    - Check exact alarm policy or battery optimizations

---

### Roadmap

- Inline on‑device interaction checker with curated rules
- Multi‑language OCR and parsing
- Model runtime selector (speed vs quality)
- Rich reminder schedules (PRN, tapering, courses)

---

### Contributing

Contributions are welcome! Please open an issue to discuss your idea before a PR. When contributing:

- Match existing Kotlin style and Compose patterns
- Keep functions small and well‑named; prefer early returns
- Add concise KDoc for non‑trivial logic

---

### License

Add your license here (e.g., MIT). If unspecified, the repository content is provided as‑is without
any warranty.

---

### Acknowledgements

- Google ML Kit Text Recognition
- Jetpack Compose and Material3
- Firebase (Auth, Firestore, Messaging)
- RunAnywhere SDK and llama.cpp community
