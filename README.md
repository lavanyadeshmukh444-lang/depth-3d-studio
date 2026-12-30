# DEPTH 3D Studio — Android App

After Effects–style 3D Scene Animator wrapped in a fullscreen, hardware-accelerated Android WebView with native photo picker support.

## Build `.apk` automatically on GitHub Actions (2 mins)

1. GitHub par ek naya repository banao (e.g. `depth-3d-studio`).
2. Is folder ki saari files (including `.github/workflows/build-apk.yml`) push ya upload karo `main` branch mein.
3. Repo ke **Actions** tab mein jao — **Build Android APK** workflow automatically chalega.
4. Green tick aane ke baad run open karo → **Artifacts** section se **`DEPTH-3D-Studio-APK`** download karo.
5. Unzip karke `app-debug.apk` apne Android phone par install kar lo!

## Local Build (Android Studio)

Open this folder in Android Studio and click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
