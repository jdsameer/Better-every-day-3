# Better Every Day — Android habit tracker

A minimal dark green habit tracker for Android. It includes the nine requested habits, daily progress, daily reflection, and local on-device persistence.

## Build an APK with GitHub Actions
1. Create a GitHub repository and upload the contents of this folder.
2. Open the repository's **Actions** tab.
3. Run **Build Android APK** (or push to the `main` branch).
4. Open the completed workflow run and download the **Better-Every-Day-APK** artifact.
5. Extract the ZIP and install `app-debug.apk` on your Android phone. Android may ask you to allow installation from that source.

The app uses a debug APK for personal testing. It is not Play Store signed.

## Build locally
Requires JDK 17 and Gradle 8.9:
`gradle assembleDebug`

APK output:
`app/build/outputs/apk/debug/app-debug.apk`

All habit data and reflection are stored locally in the app's WebView storage on your phone. Uninstalling the app or clearing its storage may erase that data.
