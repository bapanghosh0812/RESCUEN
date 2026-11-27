<div align="center">
# 🛡️ RESCUEN
 
**A community-powered public safety and emergency response app for Android.**
 
One hold of the SOS button alerts your family, the police and every RESCUEN user within 1 km, and keeps recording evidence even with the screen locked.
 
[![Google Play](https://img.shields.io/badge/Google%20Play-Live-3ddc84?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.officialrescuen.app)
[![React Native](https://img.shields.io/badge/React%20Native-0.84-61dafb?logo=react&logoColor=white)](https://reactnative.dev/)
[![Kotlin](https://img.shields.io/badge/Native-Kotlin-7f52ff?logo=kotlin&logoColor=white)](#-native-android-layer-kotlin)
[![Firebase](https://img.shields.io/badge/Backend-Firebase-ffca28?logo=firebase&logoColor=black)](https://firebase.google.com/)
[![License](https://img.shields.io/badge/license-Proprietary-blue)](#-license)
 
</div>
---
 
> ### Quick Access
> | | |
> | --- | --- |
> | **Play Store** | https://play.google.com/store/apps/details?id=com.officialrescuen.app |
> | **Website** | https://rescuen-web.netlify.app/ ([source](https://github.com/bapanghosh0812/rescuen-web)) |
> | **Team** | Two-person team: Android app and product by Bapan Ghosh; backend and cloud by Durga Das Karmakar |
> | **Stack** | React Native 0.84 (New Architecture) · TypeScript · Kotlin · Firebase (Auth, Firestore, Cloud Functions, Storage, FCM) · Google Gemini |
> | **Where to start reading** | [`WomenSafetyApp/App.tsx`](WomenSafetyApp/App.tsx) for the app, [`functions/index.js`](functions/index.js) for the backend, [`MainActivity.kt`](WomenSafetyApp/android/app/src/main/java/com/OfficialRescuen/app/MainActivity.kt) for the native SOS trigger |
 
---
 
## Contents
 
[Features](#-features) · [How an SOS works](#-how-an-sos-works) · [Architecture](#-architecture) · [Native Android layer](#-native-android-layer-kotlin) · [Backend](#-backend-cloud-functions) · [Security and privacy](#-security-and-privacy) · [Tech stack](#-tech-stack) · [Project structure](#-project-structure) · [Getting started](#-getting-started) · [Testing and release](#-testing-and-release) · [Roadmap](#-roadmap) · [Team](#-team)
 
---
 
## ✨ Features
 
| | Feature | What it does |
|---|---|---|
| 🚨 | **Three ways to raise an SOS** | Hold the panic button, press a volume key three times within 2 seconds (works on a locked screen), or ask the AI assistant. |
| 📡 | **1 km community radar** | Every RESCUEN user within 1 km gets a high-priority alert with the person's name and a live Google Maps link. Helpers see the person on a map with their distance. |
| 👨‍👩‍👧 | **Family and police SMS** | The phone itself sends an SMS with a live location link to up to 5 family contacts, and to 112 when "auto-alert police" is on. |
| 🔊 | **Siren and foreground alert** | A loud siren plays and a red, ongoing foreground notification keeps the SOS alive in the background. |
| 🎥 | **Evidence recording** | During an SOS the rear camera records video and audio in roughly 3-minute chunks, each uploaded to an owner-only evidence vault in Cloud Storage. |
| 🧭 | **Follow-Me (dead-man's switch)** | After 3 minutes without movement, the app asks "Are you safe?" out loud every 3 seconds in the user's language. With no reply in 30 seconds, it raises the SOS itself. |
| 🗣️ | **Six Indian languages** | Voice check-ins in English, Hindi, Bengali, Marathi, Tamil and Telugu. |
| 🤖 | **Gemini safety assistant** | Answers safety questions and uses function calling to trigger SOS or start and stop Follow-Me. The model runs only on the server. |
| 🔑 | **Verified sign-in** | Google Sign-In and phone OTP. The user's own number can change only once every 60 days and needs OTP again; family numbers can be edited any time. |
| ☎️ | **One-tap helplines** | 112 (emergency), 1091 (women) and 108 (ambulance). |
| 🗑️ | **Account control** | Deleting an account schedules it for removal in 30 days; signing in again within that window cancels it. |
 
---
 
## 🧭 How an SOS works
 
```
User holds SOS / presses volume key ×3 / tells the assistant
        │
        ▼
App (on the phone, instantly, no server needed)
  ├── Siren + red foreground notification
  ├── Direct SMS with a live Maps link → up to 5 family contacts (+ 112 if enabled)
  ├── Starts evidence recording → owner-only Cloud Storage
  └── Writes active_emergencies/{user} with location + 9-char geohash
        │
        ▼  Firestore trigger
Cloud Function: sendEmergencyAlert
  ├── Reads users in the same 4-char geohash cell (presence layer)
  ├── Keeps only those within 1.0 km (Haversine distance)
  ├── Sends high-priority FCM data messages in batches of 500
  ├── Writes the real nearby count back to the emergency
  └── Logs the delivery to sos_delivery_log
        │
        ▼
Nearby phones ring with the alert and show the person on the map
 
SOS cancelled → document deleted → cancelEmergencyAlert stops the siren
only on the phones that were alerted or were helping.
```
 
The family SMS and the siren run on the phone, so they work even if the backend is slow. The community alert keeps one warm Cloud Functions instance (scaling up to 200) to avoid a cold start when an SOS fires.
 
---
 
## 🏗️ Architecture
 
```
┌──────────────────────────────────┐          ┌──────────────────────────────────┐
│     RESCUEN app (React Native)    │          │          Firebase backend         │
│                                   │          │                                   │
│  App.tsx           UI and flows   │   FCM    │  sendEmergencyAlert   (trigger)   │
│  SafeJourneyEngine Follow-Me      │◀────────▶│  cancelEmergencyAlert (trigger)   │
│  EvidenceCamera    video + audio  │  calls   │  askGemini            (callable)  │
│  SecureVaultManager evidence      │◀────────▶│  sendSupportEmail     (callable)  │
│  RescuenBrain      AI bridge      │          │  restApi              (HTTPS)     │
│  NotificationManager alerts       │   data   │                                   │
│  i18n              6 languages    │◀────────▶│  Auth · Firestore · Storage · FCM │
│                                   │          │                                   │
│  Kotlin: volume-key SOS,          │          │                                   │
│  lock-screen wake, wake lock      │          │                                   │
└──────────────────────────────────┘          └──────────────────────────────────┘
```
 
- **Client:** React Native 0.84 with the New Architecture (Fabric) and React 19. Navigation with React Navigation, maps with `react-native-maps`, location with `react-native-geolocation-service`, recording with `react-native-vision-camera`, notifications with Notifee.
- **Proximity:** a 9-character geohash is stored on every presence and emergency document. The server queries a 4-character prefix range, so a lookup only scans one cell, then filters by exact distance.
- **Realtime:** Firestore snapshot listeners for live emergencies, plus high-priority FCM data messages for phones in the background or locked.
- **AI:** Google Gemini runs only inside Cloud Functions, so the API key never ships in the app.
---
 
## 📱 Native Android layer (Kotlin)
 
| File | What it does |
|---|---|
| `MainActivity.kt` | Listens for volume up/down presses. Three presses within 2 seconds bring the app to the front, wake and unlock the screen, and emit `TriggerRescueSOS` to React Native. Also shows the app over the lock screen. |
| `WakeLockModule.kt` | A native module (`RescuenWakeLock`) with `acquire()` and `release()` so the CPU stays awake while an SOS is active. |
| `WakeLockPackage.kt`, `MainApplication.kt` | Register the native module with React Native. |
 
Target SDK 36, minimum SDK 24. The manifest declares background location, SMS, camera, microphone and foreground-service permissions needed for an SOS that keeps running with the screen off.
 
---
 
## ☁️ Backend (Cloud Functions)
 
All live backend code is in [`functions/index.js`](functions/index.js) (Node.js 24, Cloud Functions v2).
 
| Function | Type | Purpose |
|---|---|---|
| `sendEmergencyAlert` | Firestore `onDocumentCreated` | Finds users within 1 km and sends them the SOS over FCM; logs delivery. |
| `cancelEmergencyAlert` | Firestore `onDocumentDeleted` | Stops the siren on the phones that were alerted or helping. |
| `askGemini` | Callable | Gemini safety assistant with three tools: `trigger_sos`, `activate_follow_me`, `deactivate_follow_me`. Signed-in users only. |
| `sendSupportEmail` | Callable | Sends support messages through Gmail SMTP (Nodemailer) and auto-replies to the user. |
| `restApi` | HTTPS | `GET /health`, `POST /v1/sos/trigger`, `POST /v1/sos/cancel`. Needs a Firebase ID token; checks an App Check token when one is sent. |
 
Secrets (Gemini key, Gmail user and app password) are stored with `firebase functions:secrets:set` and injected at runtime.
 
---
 
## 🔒 Security and privacy
 
- **No secrets in source.** API keys and mail credentials live in Firebase secrets.
- **Signed-in only.** Firestore and Storage rules require a signed-in user and deny everything not listed.
- **Owner-only evidence.** Files under `users/{uid}/evidence_vault/` can be read and written only by that user, with a 50 MB cap per file. Profile photos are capped at 8 MB.
- **Server-side proximity.** The 1 km filter runs in Cloud Functions. The radar reads a separate `presence` collection, and the `users` collection cannot be listed.
- **Authenticated callables.** The assistant and support functions reject unauthenticated calls.
Data in Firebase is encrypted in transit and at rest. This is not end-to-end encryption.
 
---
 
## 🧰 Tech stack
 
| Layer | Technologies |
|---|---|
| Mobile | React Native 0.84, React 19, TypeScript, Kotlin, React Navigation, Notifee |
| Maps and location | react-native-maps, Maps Directions, Geolocation Service, geolib, geohashing |
| Media | react-native-vision-camera, react-native-sound, react-native-tts |
| Backend | Firebase Cloud Functions (Node.js 24), Firebase Auth, Firestore, Cloud Storage, Cloud Messaging |
| AI | Google Gemini with function calling |
| Email | Nodemailer (Gmail SMTP) |
 
---
 
## 📂 Project structure
 
```
WomenSafetyApp/            React Native app (folder name kept from the first version)
├── App.tsx                Screens, SOS flow, radar, settings
├── src/utils/             SafeJourneyEngine, EvidenceCamera, SecureVaultManager,
│                          RescuenBrain, NotificationManager, i18n
├── android/app/src/main/java/com/OfficialRescuen/app/
│                          MainActivity.kt, WakeLockModule.kt (native layer)
└── __tests__/             Jest smoke test
functions/                 Live Cloud Functions (deployed)
firestore.rules            Firestore security rules
storage.rules              Cloud Storage security rules
firebase.json              Firebase project config
RELEASE_CHECKLIST.md       Step-by-step Play Store release checklist
```
 
---
 
## 🚀 Getting started
 
**Prerequisites:** Node.js 22.11+, JDK 17, Android Studio with SDK 36, Firebase CLI (`npm i -g firebase-tools`), and your own Firebase project with `google-services.json` in `WomenSafetyApp/android/app/`.
 
```bash
# Run the app
cd WomenSafetyApp
npm install
npm run android
```
 
```bash
# Deploy the backend and rules
cd functions && npm install && cd ..
firebase functions:secrets:set GEMINI_API_KEY
firebase functions:secrets:set GMAIL_USER
firebase functions:secrets:set GMAIL_APP_PASSWORD
firebase deploy --only firestore:rules,storage,functions
```
 
---
 
## ✅ Testing and release
 
- `npm test` in `WomenSafetyApp/` runs the Jest render test.
- Releases follow [`RELEASE_CHECKLIST.md`](RELEASE_CHECKLIST.md): rotate and set secrets, restrict the Maps key, enable App Check, add the release SHA-1 to Firebase, build the AAB and bump the version.
- Current build: `versionCode 27`, `versionName 2.26.35.88`.
---
 
## 🗺️ Roadmap
 
- Key all user data by Firebase `uid` instead of email, so every rule and API route is strictly owner-only.
- Connect a server-side SMS gateway as a backup to the on-device SMS.
- Turn App Check enforcement on for all backend calls.
- Add unit tests for the geohash, Follow-Me and SOS logic, and end-to-end tests for the SOS flow.
---
 
## 👥 Team
 
| | Role |
|---|---|
| **Bapan Ghosh** | Android app, native Kotlin layer, product · [Portfolio](https://bapanghosh.netlify.app/) · [GitHub](https://github.com/bapanghosh0812) |
| **Durga Das Karmakar** | Backend and cloud |
 
Support: rescuensupport@gmail.com
 
---
 
## 📄 License
 
© Bapan Ghosh. All rights reserved. This is proprietary software. It may not be copied, distributed or used without written permission from the author.
 
