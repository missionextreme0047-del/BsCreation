# BsCreation Android App

Multi-profile Android browser manager (up to 50 isolated profiles) built with Kotlin, Jetpack Compose, Material 3, Room, Hilt, WorkManager, Foreground Services, and 8 multi-process AIDL WebView worker slots.

## Build APK Without a PC (GitHub Actions)
1. Extract this ZIP on your phone.
2. Create a new repository on github.com named `BsCreation`.
3. Upload the extracted files and folders (`app/`, `.github/`, `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`) to the repository.
4. Open the **Actions** tab on GitHub and wait 3-5 minutes for **Build BsCreation APK** to finish.
5. Download the `BsCreation-debug-apk` artifact, extract `app-debug.apk`, and install it on your Android phone.
