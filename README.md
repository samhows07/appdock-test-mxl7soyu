# Sam Test — Android app project

This is a complete Android Studio project that shows https://sambuilder.unaux.com inside a full screen WebView.

## Build the APK on GitHub (no Android Studio needed)

1. Create a new repository on GitHub and upload every file in this folder.
2. Open the Actions tab. The "Build APK" workflow runs on every push.
3. When it finishes, open the run and download the `app-debug` artifact.
4. Unzip the artifact to get `app-debug.apk` and install it on the phone.

## Build the APK on your computer

1. Install Android Studio and open this folder.
2. Let Gradle sync finish, then choose Build, Build Bundle(s) / APK(s), Build APK(s).
3. The APK lands in `app/build/outputs/apk/debug/`.

## Change the app

- App name: `app/src/main/res/values/strings.xml`
- Start address: `START_URL` in `app/src/main/java/com/samtest/app/MainActivity.java`

- Package name: com.samtest.app (`applicationId` in `app/build.gradle`)
