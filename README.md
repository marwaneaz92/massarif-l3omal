# دفتر الحرفي – Tradesman Manager

Offline-first starter application for tradesmen, with Arabic RTL dashboard, monthly filtering, income/expense/investment entries, customer balances, simple projects, cash balance, receipt image attachment, editable records, and JSON backup/restore.

## Run locally
Open `index.html` in a modern browser. For offline/PWA service worker support, serve the folder through a local or hosted HTTP server.

## Build Android APK with GitHub Actions
1. Create a GitHub repository and upload all project files (including `.github/workflows/android-apk.yml`).
2. Push to the `main` branch.
3. Open GitHub → Actions → **Build Android APK** → Run workflow.
4. When finished, download the `tradebook-debug-apk` artifact.
5. Install the APK on your Android phone. Android may ask you to allow installation from your browser/files app.

## Local Android build
Install Node.js 20+, Java 17, and Android Studio/Android SDK.
```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```
APK output: `android/app/build/outputs/apk/debug/app-debug.apk`

## Data & limitations
Records are saved in browser localStorage in this starter. Keep regular JSON backups from Settings. For a production accounting app, migrate to SQLite/Capacitor Preferences with encrypted backup and add audit-safe accounting, customer/project-linked expense allocation, invoice PDF, OCR, and stronger data validation. This is a functional starter/MVP, not certified accounting software.
