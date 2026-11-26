# Bogdyy Edus Android shell

This is a small native Android WebView wrapper for the existing private Hatchable app.

- Application ID: `ro.bogdyy.edus`
- Minimum Android: 6.0 (API 23)
- Start URL: `https://bogdyy-edus-fqjq.hatchable.site`
- Authentication and data remain on the existing Hatchable origin/backend.
- Internet permission is required; cleartext HTTP traffic is disabled.

The Android project is stored under `public/android/` so it can be included when the Hatchable project files are synchronized to GitHub. It is not a second copy of the app or database.

Build an APK from this directory with Android Gradle Plugin 8.7.3 and JDK 17. A GitHub Actions workflow can run `assembleDebug` and upload `app/build/outputs/apk/debug/app-debug.apk` as an artifact.

Important: this is a network-dependent wrapper, not an offline copy. Login/session behavior must be tested on a real Android device before distributing the APK.