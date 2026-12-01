# PENNY: Android project (com.penny.finance)

Capacitor + Vite wrapper around the PENNY web app (`index.html`). Fully offline: no CDN, fonts or network calls.

## Get the APK (no Android Studio needed)
1. Create a free GitHub repo and upload this whole folder (keep `.github/workflows`).
2. Open the repo's **Actions** tab, run **Build PENNY APK** (also runs on every push to main).
3. When it finishes, download the **PENNY-apk** artifact, unzip it, and copy `app-debug.apk` to your phone.
4. Open it and allow "Install unknown apps" once. Installs as PENNY.

## Or build locally
Needs Node 20, JDK 17, Android SDK.
```
npm install && npm run build
npx cap add android
sed -i 's/<activity/<activity android:screenOrientation="portrait"/' android/app/src/main/AndroidManifest.xml
npx @capacitor/assets generate --android
npx cap sync android
cd android && ./gradlew assembleDebug
```
APK: `android/app/build/outputs/apk/debug/app-debug.apk`

## How data is stored
All data (transactions, events, categories, settings) is one JSON document kept in Android's native app storage (Capacitor Preferences / SharedPreferences), mirrored in the WebView's localStorage. It survives app restarts and phone reboots, and is removed only if you uninstall the app or clear its data. Backups: Settings > Backup creates JSON/CSV and opens the Android share sheet (save to Files, Drive, WhatsApp...). No storage permissions are needed. Restore by pasting JSON or picking the file.

## Moving your data from the web version
The web version's storage lives in the browser and cannot be read by the app. In the web app: Settings > Full JSON backup > Copy. In the APK: Settings > Restore backup > paste > Merge.

## Notes
- Debug-signed APK: fine for personal use. For Play Store, build a signed release.
- Back button closes dialogs, then returns Home, then exits.
