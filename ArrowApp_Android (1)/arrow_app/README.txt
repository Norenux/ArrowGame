# Arrow App — Android Project

## How to build the APK (5 minutes)

### Step 1 — Install Android Studio
Download free from: https://developer.android.com/studio

### Step 2 — Open this project
1. Unzip this folder
2. Open Android Studio
3. Click "Open" and select the `android_project` folder

### Step 3 — Build the APK
1. Wait for Gradle to sync (first time takes ~2 min)
2. Go to menu: Build → Build Bundle(s) / APK(s) → Build APK(s)
3. Click "locate" when it says "APK generated"
4. Your APK is at: app/build/outputs/apk/debug/app-debug.apk

### Step 4 — Install on your phone
Option A (USB):
- Enable Developer Options on your phone (Settings → About → tap Build Number 7 times)
- Enable USB Debugging
- Connect USB, run: adb install app-debug.apk

Option B (direct):
- Copy the APK to your phone via USB or email it to yourself
- On your phone: Settings → Security → enable "Unknown Sources"
- Tap the APK file to install

---
## Alternative: Use as a web app (no build needed)
Open `app/src/main/assets/index.html` in Chrome on your phone,
tap the menu (⋮) → "Add to Home Screen" — works like an app, portrait + landscape.
