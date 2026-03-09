# Appium testing with Android app
* [Android Studio](https://developer.android.com/studio)
  * ANDROID_HOME and JAVA_HOME
* [Appium](https://appium.io/)


## Step 1 :: Build APK file from flutter project and install
```
$flutter doctor
$flutter build apk

Running Gradle task 'assembleRelease'...                          154.0s
✓ Built build/app/outputs/flutter-apk/app-release.apk (48.1MB)
```

Install app to Android device or emulator
* `adb` in folder ANDROID_HOME/platform-tools
```
$adb devices
List of devices attached
emulator-5554	device

$adb install  build/app/outputs/flutter-apk/app-release.apk
```