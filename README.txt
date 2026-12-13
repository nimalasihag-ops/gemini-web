GEMINI WEB - Android WebView app
================================

1. Install Android Studio (Koala or newer): https://developer.android.com/studio
2. Unzip this folder anywhere.
3. Android Studio: File > Open > select the GeminiWeb folder.
4. Wait for the Gradle sync to finish (first run downloads the SDK, a few minutes).
5. Build > Build Bundle(s) / APK(s) > Build APK(s).
6. The APK is at: app/build/outputs/apk/debug/app-debug.apk
7. Copy it to your phone, allow "Install unknown apps", and install.

To change the website: edit START_URL in app/src/main/java/com/example/geminiweb/MainActivity.kt

Known limits:
- Google sign-in may say "This browser or app may not be secure" inside any WebView.
  If you are already signed in on the phone's Chrome, cookies do not carry over.
- Debug APKs are for personal use. For the Play Store you need a signed release build.
