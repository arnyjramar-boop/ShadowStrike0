# SHADOWSTRIKE Android project

This project wraps the supplied `shadowstrike4.html` game in a native Android
WebView. The original game HTML is copied unchanged to
`app/src/main/assets/index.html`.

## Build an APK

1. Install **Android Studio** (current stable) and its Android SDK Platform 35.
2. Open this `ShadowStrikeAndroid` folder in Android Studio.
3. Allow Gradle to sync and install any requested Android build components.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will show the generated APK location, normally:
   `app/build/outputs/apk/debug/app-debug.apk`

For a shareable release APK, use **Build > Generate Signed Bundle / APK...**
and follow the signing wizard.

## App details

- App name: SHADOWSTRIKE
- Application ID: `com.shadowstrike.game`
- Minimum Android version: Android 6.0 (API 23)
- Landscape, immersive full-screen game display
- JavaScript and DOM storage enabled for the game and saved progress
- Original touch controls and game logic retained

This environment does not include the Android SDK/Gradle build toolchain, so
this is a ready-to-open Android Studio project, not a precompiled APK.


## Build an APK using GitHub from a phone (no Android Studio)

1. Create a GitHub repository and upload the contents of this project folder.
2. In the repository, open the **Actions** tab.
3. Choose **Build ShadowStrike APK** from the workflow list.
4. Tap **Run workflow** and confirm **Run workflow**.
5. Wait for the workflow to finish successfully.
6. Open the completed run and find **Artifacts**.
7. Download `ShadowStrike-debug-apk`, unzip it, and install `app-debug.apk` on your Android device.

The workflow is included at `.github/workflows/android.yml`. It builds a debug APK; it does not create a Play Store release-signed APK.
