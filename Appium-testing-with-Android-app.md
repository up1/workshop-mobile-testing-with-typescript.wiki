# Appium testing with Android app
* [Android Studio](https://developer.android.com/studio)
  * ANDROID_HOME and JAVA_HOME
* [Appium](https://github.com/appium/appium)
  * [Migrate v2 to V3](https://appium.io/docs/en/latest/guides/migrating-2-to-3/)


## Step 1 :: Build APK file from flutter project and install
```
$flutter doctor

$flutter devices
$flutter emulators

$flutter run -d <deviceID>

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

$adb install -r build/app/outputs/flutter-apk/app-release.apk
```

## Step 2 :: Start appium server
* [NodeJS](https://nodejs.org/en)
```
$npm install -g appium

$appium --version
3.2.1
```

Check drivers list
* [UIAutomator for Android app](https://appium.io/docs/en/latest/quickstart/uiauto2-driver/)
```
$appium driver list

✔ Listing available drivers (rerun with --verbose for more info)
- uiautomator2 [not installed]
- xcuitest [not installed]
- espresso [not installed]
- mac2 [not installed]
- windows [not installed]
- safari [not installed]
- gecko [not installed]
- chromium [not installed]
```

Install uiautomator2
```
$appium driver install uiautomator2
$appium driver list
```

Check appium configurations for UIAutomator
```
$appium driver doctor uiautomator2
```


Start Appium server
```
$appium

or 

$appium --allow-insecure=uiautomator2:adb_shell
```

## Step 3 :: Install Appium Inspector
* [Appium Inspector](https://appium.github.io/appium-inspector/latest/)
* [Download](https://github.com/appium/appium-inspector/releases)
* Features
  * Connect to app
  * Inspect elements
  * Record test script

Configuration with package name
```
{
  "platformName": "Android",
  "appium:automationName": "UiAutomator2",
  "appium:appPackage": "com.example.ui",
  "appium:deviceName": "emulator-5554"
}
```

Configuration with APK file
* appium:app
