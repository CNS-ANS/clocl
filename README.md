# Aura Study Chronometer (Android / Web)

A low-CPU, glassmorphic, anti-burn-in Study Chronometer (Pomodoro, Stopwatch, Ambient Clock) with YPT-style analytics, study heatmaps, streaks, unlimited daily history (IndexedDB), haptic feedback, Always-On Wake Lock, and interactive Android notifications.

## Build Android APK Automatically on GitHub (No Android Studio Needed)

1. Create a new repository on GitHub (e.g. `aura-study-chronometer`).
2. Extract this ZIP and upload all files (including the hidden `.github/workflows/build-apk.yml` folder) to the repository's `main` branch.
3. Open the **Actions** tab on GitHub.
4. Click **Build Aura Study Android APK** -> **Run workflow** (or wait for the automatic build triggered by your push).
5. Once finished (~3–4 minutes), download **AuraStudy-Android-Debug-APK** from the Artifacts section and install `app-debug.apk` on your Android phone.

## Important Android Setup After Installing APK
- **Notifications:** Allow Notifications when prompted so the live timer bar and completion alarms appear.
- **Prevent Background Killing:** Go to Android **Settings -> Apps -> Aura Study -> Battery -> Unrestricted** (or disable Battery Optimization). This stops OEM battery savers (MIUI, OneUI, ColorOS, FunTouch) from closing the timer in the background.
