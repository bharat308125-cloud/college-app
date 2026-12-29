# College Android App

Fresh Android application built around the supplied College attendance HTML app.

- Application ID: `com.bharat.college`
- App name: `College`
- Minimum Android: 6.0 (API 23)
- WebView stores app data locally on the device.
- Native Android Save As and JSON file picker are wired for backup/restore.

## Build
Open this folder in Android Studio, or run `gradle assembleDebug` with Gradle 8.9 and Android SDK 35 installed.
The GitHub Actions workflow builds a debug APK and uploads it as `college-apk`.

## Important
This is a new app identity. It does not share the old Class Attendance app's local storage.
