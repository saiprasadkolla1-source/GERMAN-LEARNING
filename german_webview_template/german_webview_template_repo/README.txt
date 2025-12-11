German Learning WebView Android Project
======================================

This Android Studio project wraps your HTML file into a WebView.

Included asset: German Learning Master.html
(Original file uploaded by user.) Please see the project 'app/src/main/assets/German Learning Master.html'.

IMPORTANT: This environment cannot run Android SDK builds. To produce an APK:

1. Install Android Studio (or use command-line Gradle with Android SDK).
2. Open this folder as a project in Android Studio.
3. Let Gradle sync and download required components.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The generated APK will be in app/build/outputs/apk/.

Alternatively, you can add a GitHub Actions workflow to build automatically.

File referenced from upload: /mnt/data/German Learning Master.html. fileciteturn0file0


GitHub Actions CI
-----------------
A workflow has been added at `.github/workflows/android-build.yml` which will build the APK when you push to the `main` branch. The built APK is uploaded as a workflow artifact named `app-release-apk`.
