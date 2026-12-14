# 🏥 MediLink – Smart Health Companion

> **A comprehensive healthcare ecosystem that bridges the gap between doctors, patients, and pharmacies using AI and automation.**

[![React](https://img.shields.io/badge/React-18.3.1-blue.svg)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8.3-blue.svg)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5.4.19-646CFF.svg)](https://vitejs.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-11.10.0-FFCA28.svg)](https://firebase.google.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4.17-38B2AC.svg)](https://tailwindcss.com/)
[![Android](https://img.shields.io/badge/Android-minSdk%2024-green.svg)](https://developer.android.com/)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9.x-orange.svg)](https://kotlinlang.org/)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Key Features](#-key-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Setup Guide](#-setup-guide)
- [Environment Variables](#-environment-variables)
- [Project Structure](#-project-structure)
- [API Integrations](#-api-integrations)
- [Usage Guide](#-usage-guide)
- [Development](#-development)
- [Building for Production](#-building-for-production)
- [Deployment](#-deployment)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

**MediLink** is a full-stack healthcare application designed to transform healthcare access from reactive to proactive. It combines AI-powered prescription reading, drug interaction checking, symptom analysis, air quality monitoring, first aid guidance, and intelligent medicine reminders into one seamless ecosystem.

### Project Type
- **Web application**: React + TypeScript + Firebase (source included in this repository)
- **Android application**: Documentation is included, but the Android source and downloadable archive were not present in the supplied project files.
- **Domain**: Healthcare, AI, Automation, IoT (Optional extension)

---

## 🔍 Problem Statement

Accessing medicines, understanding prescriptions, and ensuring safe self-care is still a broken process in India — often leading to confusion, overdose, or harmful drug interactions.

### Key Challenges Addressed

| Challenge | Description |
|-----------|-------------|
| **Unreadable Prescriptions** | Most prescriptions are handwritten, making it difficult for patients to understand dosages and names |
| **Unsafe Combinations** | Patients often take medicines with overlapping compounds |
| **Poor Medical Awareness** | Lack of knowledge about symptoms and basic first aid |
| **Forgetfulness** | Missed doses due to no structured reminders |
| **Re-order Delays** | No link between prescription and pharmacy APIs |

---

## ✨ Key Features

### 📸 Prescription Reader (OCR)
- **Upload & Extract**: Scan and extract medicine details from handwritten prescriptions
- **AI-Powered Analysis**: Uses OCR technology to digitize prescription data
  - **Web**: Planned integration with Google Cloud Vision
  - **Android**: On-device ML Kit Text Recognition with local LLM parsing via RunAnywhere SDK
- **Medicine List Management**: View and manage all your prescriptions in one place

### ⚠️ Drug Interaction Checker
- **Safety Warnings**: Warn users if two medicines conflict
- **Real-time Validation**: Check interactions before taking medications
- **Visual Alerts**: Clear indicators for potential drug interactions
- **Local Processing**: On-device interaction checking in Android app

### 🌿 Air Quality Index (AQI) Tracker
- **Real-time Monitoring**: Show Air Quality Index for user's current city
- **Location-based**: Automatic detection or manual city search
- **Dual Standards**: Supports both US and India AQI standards
- **Pollutant Breakdown**: Detailed PM2.5, PM10, O₃, NO₂, SO₂, CO levels
- **Health Recommendations**: Personalized advice based on AQI levels

### 🤒 Symptom Checker
- **AI-Powered Analysis**: Suggest possible conditions using symptom-based ML classification
- **Comprehensive Database**: Covers 50+ common symptoms with detailed information
- **Severity Assessment**: Categorizes symptoms as mild, moderate, or severe
- **Personalized Recommendations**: Actionable advice for each symptom
- **Fallback System**: Works offline with intelligent rule-based analysis

### 🩹 First Aid Guide
- **Quick Access**: Essential emergency steps for common situations
- **Comprehensive Topics**: CPR, Wound Care, Choking, Burns, Bleeding, Shock
- **Step-by-Step Instructions**: Detailed procedures with visual indicators
- **Search Functionality**: Quick access to specific topics
- **Emergency Numbers**: Location-aware emergency contact information

### ⏰ Medicine Reminder
- **Smart Scheduling**: Notifications & intelligent scheduling
- **Multiple Repeat Options**: None, Daily, or Weekly (with specific days)
- **Alarm System**: Real alarm sound with Web Audio API (Web) / Exact alarms (Android)
- **Snooze Functionality**: 5, 10, or 15-minute snooze options
- **Local Persistence**: All reminders saved in browser localStorage (Web) / DataStore (Android)
- **Enable/Disable Toggle**: Control reminders individually

### 🔐 Authentication & User Management
- **Firebase Authentication**: Secure email/password authentication across both platforms
- **Protected Routes**: Dashboard pages require authentication
- **User Profiles**: Store and manage user information
- **Session Management**: Automatic login persistence

### 📊 Dashboard
- **Health Overview**: Quick stats and insights
- **Active Prescriptions**: View current medications
- **Today's Reminders**: See scheduled medicine reminders
- **Safety Alerts**: Drug interaction warnings
- **Integrated Widgets**: All features accessible from one place

---

## 🏗 Architecture

### Web Application (React)
- **UI Layer**: React Components with TypeScript
- **Styling**: Tailwind CSS with shadcn/ui components
- **State Management**: React Context + Custom Hooks
- **Routing**: React Router
- **Data Fetching**: React Query
- **Build Tool**: Vite
- **Authentication**: Firebase Auth
- **Database**: Firestore (optional)

### Android Application (Kotlin)
- **UI Layer**: Jetpack Compose (Material3)
- **Architecture**: MVVM with ViewModel, State/Flow
- **AI/ML**: ML Kit OCR + RunAnywhere SDK (local LLM via llama.cpp)
- **Data Layer**: Firebase Firestore, DataStore
- **Background Tasks**: WorkManager for reminders
- **Notifications**: FCM + Local notifications

### Shared Backend
- **Authentication**: Firebase Auth
- **Database**: Firestore
- **Analytics**: Firebase Analytics
- **Cloud Messaging**: FCM

---

## 🛠 Tech Stack

### Web Application
| Technology | Version | Purpose |
|------------|---------|---------|
| **React** | 18.3.1 | UI framework |
| **TypeScript** | 5.8.3 | Type safety |
| **Vite** | 5.4.19 | Build tool & dev server |
| **Tailwind CSS** | 3.4.17 | Utility-first CSS |
| **shadcn/ui** | Latest | Component library (Radix UI) |
| **React Router** | 6.30.1 | Client-side routing |
| **React Query** | 5.83.0 | Data fetching & caching |
| **Firebase** | 11.10.0 | Auth, Firestore, Analytics |

### Android Application
| Technology | Version | Purpose |
|------------|---------|---------|
| **Kotlin** | 1.9.x | Primary language |
| **Java** | 17 | Build tools |
| **Jetpack Compose** | 2024.x | UI framework |
| **Material3** | Latest | Design system |
| **ML Kit** | Latest | On-device OCR |
| **RunAnywhere SDK** | Latest | Local LLM (llama.cpp) |
| **Firebase** | Latest | Auth, Firestore, FCM, Analytics |

### Backend & Services
| Service | Purpose |
|---------|---------|
| **Firebase Auth** | User authentication (shared) |
| **Firebase Firestore** | Database (shared) |
| **Firebase FCM** | Push notifications (Android) |
| **Firebase Analytics** | Usage analytics (shared) |
| **OpenWeatherMap API** | Air quality data |
| **Hugging Face Inference API** | AI symptom analysis |
| **Google Cloud Vision** | OCR (planned for web) |

### Development Tools
- **ESLint** - Code linting (web)
- **PostCSS** - CSS processing (web)
- **Autoprefixer** - CSS vendor prefixes (web)
- **Android Studio** - IDE for Android development

---

## 📦 Prerequisites

### Web Application
Before you begin, ensure you have the following installed:

- **Node.js** 18.0.0 or higher ([Download](https://nodejs.org/))
- **npm** (comes with Node.js) or **yarn** or **pnpm**
- **Git** ([Download](https://git-scm.com/))
- A modern web browser (Chrome, Firefox, Edge, Safari)

### Android Application
- **Android Studio** (Giraffe/Koala or newer)
- **Android SDK** 36, Build Tools updated
- **JDK** 17
- A physical Android device with ARM64 is strongly recommended for on-device LLM. Emulators may not support the included llama.cpp binaries.

### Optional but Recommended
- **Firebase Account** (for authentication)
- **OpenWeatherMap API Key** (for AQI features)
- Code editor (VS Code recommended)

---

## 🚀 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/Kanishka1179/Medilink-healthcare-app.git
cd Medilink-healthcare-app/WebAPP/medilink-web
```

### Step 2: Install Dependencies

#### Web Application
Using **npm**:
```bash
npm ci
```

### Step 3: Create Environment File

Create a local `.env` file from the included template in the `WebAPP/medilink-web` directory:

```bash
# Windows (PowerShell)
Copy-Item .env.example .env

# Linux/Mac
cp .env.example .env
```

---

## ⚙️ Setup Guide

### 1. Firebase Authentication Setup

Follow the detailed guide in [`FIREBASE_SETUP.md`](./WebAPP/medilink-web/docs/FIREBASE_SETUP.md) for step-by-step instructions.

**Quick Steps:**
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project
3. Enable Email/Password authentication
4. Register your web app
5. Copy the configuration values

The Android source is not included in this repository upload. See [AndroidAPP/README.md](./AndroidAPP/README.md) for the documentation retained from the supplied project.

### 2. OpenWeatherMap API Setup (Optional but Recommended)

1. Sign up at [OpenWeatherMap](https://openweathermap.org/api)
2. Get your free API key
3. Add it to your `.env` file (see below)

### 3. Environment Variables

#### Web Application
Add the following to your `.env` file:

```env
# Firebase Configuration
VITE_FIREBASE_API_KEY=your-firebase-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789
VITE_FIREBASE_APP_ID=1:123456789:web:abcdef

# OpenWeatherMap API (Optional - for AQI features)
VITE_OPENWEATHER_API_KEY=your-openweather-api-key
```

**Important Notes:**
- Replace all placeholder values with your actual credentials
- Never commit `.env` files or API keys to version control
- The `VITE_` prefix is required for Vite to expose variables
- Restart the dev server after modifying `.env`

### 4. Start Development Server

#### Web Application
```bash
npm run dev
```

The application will be available at `http://localhost:8080` (or the port shown in terminal).

#### Android Application
From Android Studio, click the Run button or use Gradle commands above.

---

## 📁 Project Structure

### Web Application Structure
```
medilink-web/
├── public/                 # Static assets
│   ├── favicon.ico
│   └── robots.txt
├── src/
│   ├── components/         # React components
│   │   ├── ui/            # shadcn/ui components
│   │   ├── Navbar.tsx
│   │   ├── Sidebar.tsx
│   │   └── ProtectedRoute.tsx
│   ├── contexts/          # React contexts
│   │   └── AuthContext.tsx
│   ├── hooks/             # Custom React hooks
│   │   ├── useAlarm.ts
│   │   └── useEmergencyNumber.ts
│   ├── lib/               # Utilities & configs
│   │   ├── firebase.ts
│   │   └── utils.ts
│   ├── pages/             # Page components
│   │   ├── Auth.tsx
│   │   ├── Dashboard.tsx
│   │   ├── Prescriptions.tsx
│   │   ├── Reminders.tsx
│   │   ├── AQI.tsx
│   │   ├── FirstAid.tsx
│   │   ├── Settings.tsx
│   │   └── Landing.tsx
│   ├── services/          # API services
│   │   └── symptomChecker.ts
│   ├── App.tsx            # Main app component
│   ├── main.tsx          # Entry point
│   └── index.css         # Global styles
├── docs/                  # Documentation
│   ├── FIREBASE_SETUP.md
│   └── QUICK_START.md
├── .env                   # Environment variables (create this)
├── package.json
├── tsconfig.json
├── tailwind.config.ts
└── vite.config.ts
```

The Android project structure described in [AndroidAPP/README.md](./AndroidAPP/README.md) is
reference documentation only; Android source files and SDK archives were not present in the
supplied project.

---

## 🔌 API Integrations

### Current Integrations

| API | Purpose | Status | Documentation |
|-----|---------|--------|---------------|
| **Firebase Auth** | User authentication (shared) | ✅ Active | [Firebase Docs](https://firebase.google.com/docs/auth) |
| **Firebase Firestore** | Data storage (shared) | ✅ Active | [Firebase Docs](https://firebase.google.com/docs/firestore) |
| **OpenWeatherMap** | Air Quality Index | ✅ Active | [OpenWeather Docs](https://openweathermap.org/api) |
| **Hugging Face** | AI Symptom Analysis | ✅ Active (with fallback) | [Hugging Face Docs](https://huggingface.co/docs/api-inference) |
| **ML Kit** | On-device OCR (Android) | ✅ Active | [ML Kit Docs](https://developers.google.com/ml-kit) |
| **RunAnywhere SDK** | Local LLM (Android) | ✅ Active | [RunAnywhere Docs](https://runanywhere.com/docs) |

### Planned Integrations

| API | Purpose | Status |
|-----|---------|--------|
| **Google Cloud Vision** | OCR for prescriptions (Web) | 🔄 Planned |
| **DrugBank / RxNav** | Drug interaction checking | 🔄 Planned |
| **1mg / NetMeds** | Auto medicine ordering | 🔄 Planned |
| **Infermedica** | Advanced symptom analysis | 🔄 Planned |

---

## 📖 Usage Guide

### Authentication

1. **Sign Up**: Navigate to `/auth` (Web) or open the Android app and create a new account
2. **Login**: Use your credentials to sign in
3. **Protected Routes**: Dashboard features require authentication

### Prescription Management

#### Web Application
1. Go to **Prescriptions** page from the sidebar
2. Click **"Upload Prescription"**
3. Upload an image of your prescription
4. View extracted medicine details (OCR feature in development)

#### Android Application
1. Go to the "Scan Rx" tab
2. Tap "Capture Photo" or "Upload Image" and select a clear prescription image
3. The app will:
   - Extract text on-device (ML Kit)
   - Validate that it looks like a prescription (heuristic)
   - Parse medicines locally with an LLM (RunAnywhere SDK)
   - Display structured medicines, and let you create reminders
4. Optionally review the raw OCR text and any interaction warnings

### Medicine Reminders

#### Web Application
1. Navigate to **Reminders** page
2. Click **"Add Reminder"**
3. Fill in:
   - Medicine name
   - Time (24-hour format, e.g., 09:00, 14:30)
   - Repeat option (None/Daily/Weekly)
   - Enable toggle
4. When reminder triggers:
   - Alarm sound plays
   - Use **Snooze** (5/10/15 min) or **Stop** to dismiss
5. One-time reminders auto-disable after firing

**Tip**: For quick testing, set time to current minute. The scheduler checks every ~5 seconds.

#### Android Application
1. Navigate to **Reminders** page
2. Click **"Add Reminder"**
3. Fill in:
   - Medicine name
   - Time
   - Repeat option
4. When reminder triggers:
   - Exact alarm sound plays
   - Use **Snooze** or dismiss notification
5. Reminders use WorkManager for reliable scheduling

### Symptom Checker

1. Go to **Dashboard** or dedicated Symptom Checker
2. Enter your symptoms (e.g., "headache, fever, fatigue")
3. Click **"Analyze Symptoms"**
4. View:
   - Possible conditions
   - Recommendations
   - Severity level
   - Important advice

### Air Quality Monitor

1. Navigate to **AQI** page
2. Allow location access (or search manually)
3. View:
   - Current AQI level
   - Pollutant breakdown
   - Health recommendations
4. Search for any city worldwide

### First Aid Guide

1. Go to **First Aid** page
2. Browse topics or use search
3. Click on any topic for detailed instructions
4. Follow step-by-step procedures
5. Note emergency contact numbers

---

## 💻 Development

### Web Application Scripts

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Build in development mode
npm run build:dev

# Preview production build
npm run preview

# Run linter
npm run lint
```

### Android Application Development

From Android Studio:
- Build > Make Project
- Run button for debugging

From terminal:
```bash
# Clean and build
./gradlew clean build

# Assemble debug APK
./gradlew assembleDebug

# Install on connected device
./gradlew installDebug
```

### Development Server

#### Web Application
- **URL**: `http://localhost:8080`
- **Hot Reload**: Enabled (changes reflect immediately)
- **Port**: Configurable in `vite.config.ts`

#### Android Application
- **Device Required**: Physical ARM64 device recommended
- **Debugging**: Use Android Studio debugger
- **Hot Reload**: Jetpack Compose preview updates

### Code Style

#### Web Application
- **Linter**: ESLint with React plugins
- **Formatter**: Prettier (recommended)
- **TypeScript**: Strict mode enabled

#### Android Application
- **Kotlin Style**: Follow Android Kotlin style guides
- **Compose Patterns**: Use modern Compose patterns
- **Documentation**: Add KDoc for non-trivial logic

---

## 🏗 Building for Production

### Web Application Build

```bash
npm run build
```

This creates an optimized production build in the `dist/` directory.

#### Build Output
```
dist/
├── index.html
├── assets/
│   ├── index-[hash].js
│   └── index-[hash].css
└── ...
```

#### Preview Production Build
```bash
npm run preview
```

This serves the production build locally for testing.

### Android Application Build

From terminal:
```bash
# Build release APK
./gradlew assembleRelease

# Build release AAB (for Google Play)
./gradlew bundleRelease
```

---

## 🚢 Deployment

### Web Application Deployment

#### Recommended Platforms

- **Vercel** (Recommended) - Zero-config deployment
- **Netlify** - Easy static hosting
- **Firebase Hosting** - Integrated with Firebase
- **GitHub Pages** - Free for public repos

#### Vercel Deployment

1. Install Vercel CLI:
   ```bash
   npm i -g vercel
   ```

2. Deploy:
   ```bash
   vercel
   ```

3. Add environment variables in Vercel dashboard

#### Netlify Deployment

1. Connect your GitHub repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `dist`
4. Add environment variables in Netlify dashboard
5. Deploy

#### Firebase Hosting

1. Install Firebase CLI:
   ```bash
   npm install -g firebase-tools
   ```

2. Login:
   ```bash
   firebase login
   ```

3. Initialize:
   ```bash
   firebase init hosting
   ```

4. Build and deploy:
   ```bash
   npm run build
   firebase deploy
   ```

### Android Application Deployment

#### Google Play Store
1. Generate signed APK/AAB using release build
2. Upload to Google Play Console
3. Complete store listing and privacy policy
4. Submit for review

#### Alternative Distribution
- GitHub Releases
- Direct APK distribution
- Enterprise distribution

### Environment Variables in Production

#### Web Application
Make sure to add all environment variables in your hosting platform's dashboard:
- `VITE_FIREBASE_API_KEY`
- `VITE_FIREBASE_AUTH_DOMAIN`
- `VITE_FIREBASE_PROJECT_ID`
- `VITE_FIREBASE_STORAGE_BUCKET`
- `VITE_FIREBASE_MESSAGING_SENDER_ID`
- `VITE_FIREBASE_APP_ID`
- `VITE_OPENWEATHER_API_KEY` (optional)

#### Android Application
- `RAPIDAPI_KEY` in `local.properties` (for build-time injection)

---

## 🔧 Troubleshooting

### Web Application Issues

#### 1. Firebase Authentication Errors

**Error**: `Firebase: Error (auth/invalid-api-key)`
- **Solution**: Check `.env` file has correct API key and all variables start with `VITE_`

**Error**: `Firebase: Error (auth/email-already-in-use)`
- **Solution**: Email already registered. Try logging in or use different email

**Error**: `Firebase: Error (auth/weak-password)`
- **Solution**: Password must be at least 6 characters

#### 2. Environment Variables Not Loading

**Symptoms**: API calls fail, Firebase not initializing
- **Solutions**:
  1. Ensure `.env` file is in `medilink-web` directory (not root)
  2. Restart dev server after creating/modifying `.env`
  3. Verify all variable names start with `VITE_`
  4. Check for typos and no spaces around `=`

#### 3. AQI Not Loading

**Error**: "Missing OpenWeather API key"
- **Solution**: Add `VITE_OPENWEATHER_API_KEY` to `.env` file (optional feature)

**Error**: "Location permission denied"
- **Solution**: Allow location access in browser settings or search manually

#### 4. Reminder Alarm Not Playing

**Symptoms**: No sound when reminder triggers
- **Solution**: 
  - Some browsers block audio until user interaction
  - Click anywhere on page first, then test
  - Check browser audio permissions

#### 5. Protected Routes Redirecting

**Symptoms**: Always redirected to login
- **Solution**: This is expected. Sign in first to access dashboard pages

#### 6. Build Errors

**Error**: TypeScript errors
- **Solution**: Run `npm run lint` to see detailed errors

**Error**: Module not found
- **Solution**: Run `npm install` to ensure all dependencies are installed

### Android Application Issues

#### 1. Model download stuck or slow
- **Solution**: Ensure stable Wi-Fi and free storage; relaunch app
- **Check logs**: From `MyApplication` for RunAnywhere init status

#### 2. Emulator crashes on AI tasks
- **Solution**: Use a physical ARM64 device; included llama.cpp binaries target ARM

#### 3. OCR returns empty text
- **Solution**: Ensure good lighting and focus; try a higher-resolution photo

#### 4. Firebase errors (Auth/Firestore)
- **Solution**: Replace `google-services.json` with your project file and re-sync Gradle

#### 5. Notifications/reminders not firing
- **Solution**: 
  - Verify POST_NOTIFICATIONS permission (Android 13+)
  - Check exact alarm policy or battery optimizations

### Getting Help

1. Check browser console (Web) / Android Studio logcat (Android) for detailed error messages
2. Verify all environment variables are set correctly
3. Check Firebase Console for authentication errors
4. Review documentation in `docs/` folder
5. Open an issue on GitHub with error details

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### Contribution Guidelines

1. **Fork the repository**
2. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**:
   - Follow existing code style
   - Add comments for complex logic
   - Update documentation if needed

4. **Test your changes**:
   ```bash
   npm run lint
   npm run build
   ```

5. **Commit your changes**:
   ```bash
   git commit -m "Add: your feature description"
   ```

6. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

7. **Open a Pull Request**

### Code Standards

#### Web Application
- Use TypeScript for all new code
- Follow React best practices
- Write meaningful commit messages
- Add tests for new features (when applicable)
- Update README if adding new features

#### Android Application
- Match existing Kotlin style and Compose patterns
- Keep functions small and well-named; prefer early returns
- Add concise KDoc for non-trivial logic

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 🎯 Roadmap & Future Enhancements

### Phase 1 (Current)
- ✅ User authentication (shared)
- ✅ Medicine reminders (both platforms)
- ✅ Symptom checker (both platforms)
- ✅ AQI tracker (both platforms)
- ✅ First aid guide (both platforms)
- ✅ Prescription upload UI (Web) / On-device OCR (Android)
- ✅ Drug interaction checking (Android)

### Phase 2 (Planned)
- 🔄 OCR for prescription reading (Web)
- 🔄 Drug interaction checker (Web)
- 🔄 Auto medicine reorder
- 🔄 Advanced symptom analysis
- 🔄 Doctor-verified prescription validation

### Phase 3 (Future)
- 🔄 Enhanced AI capabilities (both platforms)
- 🏥 Integration with wearable IoT devices
- 🔗 Blockchain-based prescription records
- 🤖 AI-driven dosage reminders
- 📊 Health analytics dashboard

---

## 👥 Team

**CodeOrbit** - Built for VibeCode Hackathon

---

## 📞 Support & Contact

- **Documentation**: Check `docs/` folder for detailed guides
- **Issues**: Open an issue on GitHub
- **Email**: Kanishkaarora194@gmail.com

---

## 🙏 Acknowledgments

### Web Application
- **Firebase** - Authentication and backend services
- **OpenWeatherMap** - Air quality data
- **Hugging Face** - AI inference API
- **shadcn/ui** - Beautiful component library
- **Vite** - Lightning-fast build tool

### Android Application
- **Google ML Kit Text Recognition**
- **Jetpack Compose and Material3**
- **Firebase (Auth, Firestore, Messaging)**
- **RunAnywhere SDK and llama.cpp community**

---

## ⚠️ Disclaimer

**This application is for informational purposes only and should not replace professional medical advice, diagnosis, or treatment. Always seek the advice of qualified health providers with any questions you may have regarding a medical condition.**

---

<div align="center">

**Made with ❤️ by CodeOrbit Team**

[⭐ Star us on GitHub](https://github.com/Kanishka1179/Medilink-healthcare-app) | [📖 Documentation](./WebAPP/medilink-web/docs/) | [🐛 Report Bug](https://github.com/Kanishka1179/Medilink-healthcare-app/issues)

</div>
