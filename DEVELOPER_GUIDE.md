# TradePilot Pro — Developer Guide (`v1.0.17`)

Complete guide for running **TradePilot Pro** locally (Web, Desktop, Mobile), uploading to **Google Play Store**, setting up **in-app Auto-Updates**, and configuring **GitHub Actions Secrets & Variables**.

## 1. Prerequisites (One-Time Setup)

### Required for All Platforms

* **Node.js (LTS v20+):** https://nodejs.org

* **Rust (`rustup` + `cargo`):** https://rustup.rs

* Verify in terminal:

  ```
  node -v
  npm -v
  rustc -V
  cargo -V
  
  ```

### Platform-Specific SDKs

* **Windows Desktop:** Visual Studio C++ Build Tools + WebView2 (pre-installed on Windows 11).

* **macOS Desktop & iOS:** Xcode Command Line Tools (`xcode-select --install`) and full **Xcode** (for iOS).

* **Android Mobile:** **Android Studio** (SDK + Platform Tools + **NDK**) + **Java 17 (JDK 17)**:

  ```
  export JAVA_HOME="/path/to/jdk-17"
  export ANDROID_HOME="$HOME/Library/Android/sdk"   # Linux: $HOME/Android/Sdk
  export NDK_HOME="$ANDROID_HOME/ndk/<installed-ndk-version>"
  rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android
  
  ```

## 2. Quick Local Run Commands

```
npm install

```

| Command | Purpose | 
| ----- | ----- | 
| `npm run dev:web` | Instant local web & mobile browser preview (`http://localhost:8080`) | 
| `npm run dev:desktop` | Launch native Tauri desktop app locally | 
| `npm run build:desktop` | Build production desktop installer (`.exe` / `.dmg`) | 
| `npm run init:android` | Generate `src-tauri/gen/android` (one-time) | 
| `npm run dev:android` | Launch app on Android emulator / USB device | 
| `npm run build:android` | Build debug `.apk` for manual phone testing | 
| `npm run init:ios` | Generate `src-tauri/gen/ios` (macOS only, one-time) | 
| `npm run dev:ios` | Launch app on iOS simulator / device (macOS only) | 

> **Test on a real phone via Wi-Fi:** Run `npm run dev:web`, find your computer's LAN IP (`ipconfig` / `ifconfig`), and open `http://<YOUR-LAN-IP>:8080` in your phone's browser.

## 3. Google Play Store Upload & Release (Signed Android AAB)

Google Play requires a signed **`.aab` (Android App Bundle)** rather than a debug `.apk`.

### Step A — Generate Your Upload Keystore (Run Once & Back Up Safely!)

```
keytool -genkey -v -keystore tradepilot-upload.jks -keyalg RSA -keysize 2048 -validity 10000 -alias tradepilot

```

Encode it to base64 if you want GitHub Actions to sign builds automatically:

```
# macOS / Linux
base64 -i tradepilot-upload.jks | tr -d '\n' > keystore.b64
# Windows PowerShell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("tradepilot-upload.jks")) | Set-Content keystore.b64

```

> **Never commit `tradepilot-upload.jks` or `keystore.b64` to Git!** Store them safely in a password manager and GitHub Secrets.

### Step B — Build a Signed AAB Locally

```
npx tauri android build --aab

```

Configure signing in `src-tauri/gen/android/app/build.gradle.kts` (or `key.properties`) pointing to your `tradepilot-upload.jks`, alias, and passwords. Output file:

```
src-tauri/gen/android/app/build/outputs/bundle/universalRelease/app-universal-release.aab

```

### Step C — Upload to Google Play Console

1. Sign in to **Google Play Console** → **Create app** (`TradePilot Pro`, App, Free/Paid).

2. Complete **Store Listing**:

   * App icon (`512x512` PNG — use `dist/icon-512.png`)

   * Feature graphic (`1024x500` PNG)

   * Phone screenshots (at least 2)

3. Complete **App Content** declarations:

   * **Privacy Policy URL** (host a simple page stating trade logs stay local on device unless the user connects their own API key)

   * **Financial Features Declaration:** Clearly state it is a **personal trade journal, calculator, and analytics tool** — **no brokerage execution, lending, or investment advisory/tips**.

   * **Data Safety:** Declare local-only storage (and optional user-initiated Gemini API key calls if BYOK is used).

4. Go to **Release → Testing → Internal testing** (or **Closed testing**), upload your `.aab`, add testers, and roll out before promoting to **Production**.

5. **Every future Play Store update:** Increment `version` (`1.0.17` → `1.0.18`) AND Android `versionCode` (e.g., `5` → `6`).

## 4. In-App Auto-Updates (Desktop, Mobile & Web)

### A. Desktop Auto-Updates (Windows & macOS via Tauri v2 Updater)

1. **Install the updater plugin (one-time):**

   ```
   npm run tauri add updater
   
   ```

2. **Generate Tauri signing keys (one-time):**

   ```
   npx tauri signer generate -w ~/.tauri/tradepilot.key
   
   ```

   This creates:

   * Private key: `~/.tauri/tradepilot.key` → **Store in GitHub Secrets**

   * Public key: `~/.tauri/tradepilot.key.pub` → **Paste into `tauri.conf.json`**

3. **Update `src-tauri/tauri.conf.json`:**

   ```
   {
     "bundle": {
       "active": true,
       "targets": "all",
       "createUpdaterArtifacts": true
     },
     "plugins": {
       "updater": {
         "pubkey": "<CONTENT_OF_tradepilot.key.pub>",
         "endpoints": [
           "https://github.com/<your-username>/tradepilot-pro/releases/latest/download/latest.json"
         ]
       }
     }
   }
   
   ```

4. **Update `.github/workflows/tauri-release.yml` env block** inside `publish-desktop`:

   ```
   env:
     GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
     TAURI_SIGNING_PRIVATE_KEY: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY }}
     TAURI_SIGNING_PRIVATE_KEY_PASSWORD: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY_PASSWORD }}
   
   ```

   When you push a tag (`git tag v1.0.17 && git push origin v1.0.17`), `tauri-action` automatically generates signed installers **and** `latest.json`. Existing desktop apps check `latest.json` on launch and prompt users to install updates automatically!

### B. Android Mobile Auto-Updates

* **Play Store builds:** Google Play automatically delivers updates to users whenever you publish a new `.aab` with a higher `versionCode`.

* **Sideloaded APK builds:** Show a simple check against `https://api.github.com/repos/<your-username>/tradepilot-pro/releases/latest` comparing `tag_name` with the app version and linking directly to the newest `.apk`.

### C. Web Demo Auto-Updates (GitHub Pages)

* Completely automatic on every push to `main` via `.github/workflows/pages.yml`.

## 5. GitHub Actions Secrets & Variables Reference

Add these under **GitHub Repository → Settings → Secrets and variables → Actions → Repository secrets**:

### Desktop Auto-Updater (Required for Tauri In-App Updates)

| Secret Name | Value | 
| ----- | ----- | 
| `TAURI_SIGNING_PRIVATE_KEY` | Full text content of `~/.tauri/tradepilot.key` | 
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | Password set when running `tauri signer generate` | 

### Android Signed AAB & Automated Play Store Upload (Optional for CI)

| Secret Name | Value | 
| ----- | ----- | 
| `ANDROID_KEYSTORE_BASE64` | Base64 string of `tradepilot-upload.jks` | 
| `ANDROID_KEYSTORE_PASSWORD` | Keystore password | 
| `ANDROID_KEY_ALIAS` | Alias name (e.g., `tradepilot`) | 
| `ANDROID_KEY_PASSWORD` | Key password | 
| `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON` | JSON key from Google Cloud Service Account linked in Play Console API access | 

### macOS Signing & Notarization (Optional — removes "Unidentified Developer" popup)

| Secret Name | Value | 
| ----- | ----- | 
| `APPLE_CERTIFICATE` | Base64-encoded Developer ID Application `.p12` certificate | 
| `APPLE_CERTIFICATE_PASSWORD` | `.p12` export password | 
| `APPLE_SIGNING_IDENTITY` | e.g., `Developer ID Application: Your Name (TEAMID)` | 
| `APPLE_ID` | Your Apple Developer email | 
| `APPLE_PASSWORD` | App-specific password from appleid.apple.com | 
| `APPLE_TEAM_ID` | 10-character Apple Team ID | 

### Required GitHub Repository Permissions

1. **Settings → Pages → Build and deployment → Source:** `GitHub Actions`

2. **Settings → Actions → General → Workflow permissions:** `Read and write permissions`

## 6. Versioning Checklist

When bumping to the next version (e.g., `1.0.17` → `1.0.18`), keep these synchronized:

* `package.json` (`"version"`)

* `src-tauri/tauri.conf.json` (`"version"`)

* `src-tauri/Cargo.toml` (`version`)

* Header badge in `dist/index.html` (`v1.0.17`)

* Android `versionCode` (for Play Store uploads)

Then commit, tag, and push:

```
git add .
git commit -m "Release v1.0.17"
git tag v1.0.17
git push origin main
git push origin v1.0.17

```

## 7. Quick Troubleshooting

* **Missing app icons:** Run `npx tauri icon icon.png` to regenerate all files under `src-tauri/icons/`.

* **Windows SmartScreen warning on unsigned `.exe`:** Normal for unsigned indie apps; purchase an OV/EV Code Signing Certificate or use Microsoft Trusted Signing to remove it.

* **Android NDK error:** Confirm `NDK_HOME` points directly to the version folder inside `$ANDROID_HOME/ndk/`.

* **TradingView widgets blank offline:** Live charts/ticker require internet access; calculators, journal, analytics, and Demo AI work completely offline.

* **Port `8080` busy during `npm run dev:web`:** Run `npx serve dist -l 3000`.

## Microphone & Speech Recognition Permissions (Desktop & Mobile)

- **macOS (`src-tauri/Info.plist` & `src-tauri/entitlements.plist`)**: Already configured with `NSMicrophoneUsageDescription`, `NSSpeechRecognitionUsageDescription`, and `com.apple.security.device.audio-input`. Rebuild with `npm run build:desktop` so the macOS `.app` bundle picks up the updated permissions.
- **Android (`AndroidManifest.xml`)**: After running `npm run init:android`, ensure `<uses-permission android:name="android.permission.RECORD_AUDIO" />` is inside `src-tauri/gen/android/app/src/main/AndroidManifest.xml`.
- **iOS (`Info.plist`)**: After running `npm run init:ios`, add `NSMicrophoneUsageDescription` and `NSSpeechRecognitionUsageDescription` if prompted.
