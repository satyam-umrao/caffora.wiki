# 🚀 Setup & Development Guide

This guide walks through configuring the environment, installing dependencies, connecting Firebase, and launching Caffora locally on Android, iOS, and Web.

---

## 📋 System Prerequisites

1. **Node.js**: Version `18.x` or `20.x` LTS. Check your version with:
   ```bash
   node -v
   ```
2. **Package Manager**: `npm` (v9+) or `yarn` (v1.22+).
3. **Expo CLI**: Bundled automatically via `npx expo`.
4. **Git**: Version control.
5. **Physical Device or Emulator**:
   - **Android**: Android Studio emulator or physical device with USB debugging enabled.
   - **iOS**: Xcode Simulator (macOS only) or physical iPhone.
   - **Expo Go App**: Available on Google Play Store & Apple App Store for rapid testing.

---

## 🛠️ Step-by-Step Installation

### 1. Clone the Codebase

```bash
git clone https://github.com/satyam-umrao/caffora.git
cd caffora
```

### 2. Switch to Development Branch

```bash
git switch work
```

### 3. Install Dependencies

```bash
npm install
```

---

## ⚙️ Environment Configuration

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` with your Firebase project credentials:

```env
# ====================================================================
# Firebase Configuration for Caffora Development & Testing
# ====================================================================
EXPO_PUBLIC_FIREBASE_API_KEY="AIzaSyYourApiKeyHere"
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN="your-app.firebaseapp.com"
EXPO_PUBLIC_FIREBASE_PROJECT_ID="your-app-id"
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET="your-app.firebasestorage.app"
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID="your-sender-id"
EXPO_PUBLIC_FIREBASE_APP_ID="1:your-sender-id:web:your-app-id"
```

---

## 🔥 Firebase Console Setup

1. **Create Firebase Project**:
   - Visit [Firebase Console](https://console.firebase.google.com/) and create a project.
2. **Enable Authentication**:
   - Navigate to **Build > Authentication > Sign-in method**.
   - Enable **Email/Password**.
3. **Create Cloud Firestore Database**:
   - Navigate to **Build > Firestore Database**.
   - Create database in test mode or with security rules.
4. **Register Web App**:
   - In Project Overview, click the **Web** icon `</>`.
   - Copy the configuration keys into your `.env` file.
5. **Register Android App**:
   - Register an Android app with package name `com.caffora.app`.
   - Download `google-services.json` and replace the placeholder `google-services.json` in the project root.

---

## 🌱 Seeding Demo Café Listings

To populate Firestore with realistic sample cafés (photos, menus, opening hours, coordinates):

1. Go to **Firebase Console > Project Settings > Service accounts**.
2. Click **Generate new private key** and download the JSON file.
3. Save the key in the project under `scripts/serviceAccountKey.json`.
4. Run the seeder script:
   ```bash
   node scripts/seed-cafes.js
   ```

---

## 📱 Running the Application

Start the Metro bundler:

```bash
npx expo start
```

| Key / Command | Action |
| :--- | :--- |
| Press `a` or `npm run android` | Launch on Android device / emulator |
| Press `i` or `npm run ios` | Launch on iOS simulator (macOS) |
| Press `w` or `npm run web` | Launch in default web browser |
| Press `r` | Reload the Metro bundle |
| Scan QR Code | Launch directly inside the Expo Go app |

---

## 🔍 Code Quality & Linting

Run ESLint and TypeScript checks before committing code:

```bash
# Run ESLint
npm run lint

# Check TypeScript types
npx tsc --noEmit
```
