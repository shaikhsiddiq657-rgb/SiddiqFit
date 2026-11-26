SIDDIQ FIT - Android Studio project source
- App name: Siddiq Fit
- Dark theme, offline-first local data storage
- Starting weight: 115 kg; first milestone: 100 kg
- Features: daily habits, walking log, water log, workout checklist, meal guide, weight history.
- Minimum Android: 6.0 (API 23)
BUILD APK:
1. Install Android Studio on a computer.
2. Open this SiddiqFit folder as a project.
3. Let Gradle sync and install Android SDK Platform 35 if prompted.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install app-debug.apk on your Android phone.
Note: This is source project, not a compiled APK. A local Android SDK/Gradle build environment is required to produce the APK.
\nVersion 2 additions: GPS walking route/distance (approximate, requires location permission and internet map tiles) and gym exercise library by muscle group. Location route is kept locally in WebView storage. APK build still requires Android Studio/SDK.\n
APK BUILD AUTOMATION (GitHub Actions):
1. Create a GitHub account and a new repository named SiddiqFit.
2. Upload the contents of this project folder (not the ZIP itself) to the repository.
3. Open the repository Actions tab; workflow named 'Build Siddiq Fit APK' should appear.
4. Select it and tap Run workflow (or push to main to trigger).
5. When the run finishes, open the run page and download the artifact 'Siddiq-Fit-debug-apk'.
6. Extract the artifact ZIP to find app-debug.apk and install it on Android. Android may ask you to allow installation from your browser/files app.
This workflow produces a debug APK. The source project has not been compiled/tested in this environment.
