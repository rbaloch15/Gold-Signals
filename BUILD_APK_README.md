# Build GoldPulse 24/7 as an Android APK

This package wraps your latest `gold_pulse_signals.html` inside a ready-to-build Android WebView project (`com.goldpulse.signals`).

## Option 1 — Build automatically on GitHub (No Android Studio needed)
1. Unzip this folder and push it to a new GitHub repository (`main` branch).
2. Open the **Actions** tab on GitHub.
3. Wait ~2 minutes for **Build GoldPulse Android APK** to finish.
4. Download **`GoldPulse-24-7-debug-apk`** (`app-debug.apk`) and install it on your Android phone.

## Option 2 — Build locally with Android Studio
1. Open Android Studio → **Open** → select the `android/` folder.
2. Wait for Gradle Sync to finish.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Find your APK at `android/app/build/outputs/apk/debug/app-debug.apk`.

## Option 3 — Capacitor CLI (Optional)
```bash
npm install
npx cap add android
npx cap sync
npx cap open android
```
