# Software Requirements
* [NodeJS](https://nodejs.org/en)
* Appium
  * [Appium server](https://appium.io/)
  * [Appium Inspector](https://github.com/appium/appium-inspector)
  * Appium doctor
* Android app
  * [Android Studio](https://developer.android.com/studio)
  * config environment variables
    * JAVA_HOME
    * ANDROID_HOME
* iOS app
  * XCode
  * XCode Command Line Tools
* [VS Code](https://code.visualstudio.com/)
* [Flutter](https://flutter.dev/)

## Install appium server
```
$node -v
v25.1.0

$npm install -g appium
```

## Install appium doctor to check appium environments
```
$npm install -g @appium/doctor
```

check
```
$appium-doctor
```

Example result
```
info AppiumDoctor Appium Doctor v.2.1.15
WARN AppiumDoctor This package is deprecated since the Appium server version 2.4.0 and will be removed in the future.
WARN AppiumDoctor Use doctor checks (if any exist) integrated into your installed driver or plugin by running `appium driver doctor <driver_name>` or `appium plugin doctor <plugin_name>`.
info AppiumDoctor ### Diagnostic for necessary dependencies starting ###
info AppiumDoctor  ✔ APPIUM_HOME is /Users/somkiatpuisungnoen/.appium
info AppiumDoctor  ✔ The Node.js binary was found at: /Users/somkiatpuisungnoen/.nvm/versions/node/v25.1.0/bin/node
info AppiumDoctor  ✔ Node version is 25.1.0
info AppiumDoctor  ✔ Xcode is installed at: /Applications/Xcode.app/Contents/Developer
info AppiumDoctor  ✔ Xcode Command Line Tools are installed in: /Applications/Xcode.app/Contents/Developer
info AppiumDoctor  ✔ DevToolsSecurity is enabled.
info AppiumDoctor  ✔ HOME is set to: /Users/somkiatpuisungnoen
info AppiumDoctor  ✔ ANDROID_HOME is set to: /Users/somkiatpuisungnoen/Library/Android/sdk
info AppiumDoctor  ✔ JAVA_HOME is set to: /Users/somkiatpuisungnoen/data/software/jdk-25.jdk/Contents/Home
info AppiumDoctor    Checking adb, emulator, apkanalyzer
info AppiumDoctor      'adb' is in /Users/somkiatpuisungnoen/Library/Android/sdk/platform-tools/adb
info AppiumDoctor      'emulator' is in /Users/somkiatpuisungnoen/Library/Android/sdk/emulator/emulator
info AppiumDoctor      'apkanalyzer' is in /Users/somkiatpuisungnoen/Library/Android/sdk/cmdline-tools/latest/bin/apkanalyzer
info AppiumDoctor  ✔ adb, emulator, apkanalyzer exist: /Users/somkiatpuisungnoen/Library/Android/sdk
info AppiumDoctor  ✔ 'bin' subfolder exists under '/Users/somkiatpuisungnoen/data/software/jdk-25.jdk/Contents/Home'
info AppiumDoctor ### Diagnostic for necessary dependencies completed, no fix needed. ###
info AppiumDoctor 
info AppiumDoctor ### Diagnostic for optional dependencies starting ###
info AppiumDoctor  ✔ ffmpeg is installed at: /opt/homebrew/bin/ffmpeg. ffmpeg version 8.0 Copyright (c) 2000-2025 the FFmpeg developers
WARN AppiumDoctor  ✖ mjpeg-consumer cannot be found.
info AppiumDoctor  ✔ set-simulator-location is installed
info AppiumDoctor  ✔ idb and idb_companion are installed
info AppiumDoctor  ✔ applesimutils is installed at: /opt/homebrew/bin/applesimutils. Installed versions are: applesimutils 0.9.12
WARN AppiumDoctor  ✖ ios-deploy cannot be found
WARN AppiumDoctor  ✖ bundletool.jar cannot be found
WARN AppiumDoctor  ✖ gst-launch-1.0 and/or gst-inspect-1.0 cannot be found
info AppiumDoctor ### Diagnostic for optional dependencies completed, 4 fixes possible. ###
info AppiumDoctor 
info AppiumDoctor ### Optional Manual Fixes ###
info AppiumDoctor The configuration can install optionally. Please do the following manually:
WARN AppiumDoctor  ➜ mjpeg-consumer module is required to use MJPEG-over-HTTP features. Please install it with 'npm i -g mjpeg-consumer'.
WARN AppiumDoctor  ➜ ios-deploy is used as a fallback command to install iOS applications to real device. Please read https://github.com/ios-control/ios-deploy/ to install it
WARN AppiumDoctor  ➜ bundletool.jar is used to handle Android App Bundle. Please read http://appium.io/docs/en/writing-running-appium/android/android-appbundle/ to install it
WARN AppiumDoctor  ➜ gst-launch-1.0 and gst-inspect-1.0 are used to stream the screen of the device under test. Please read https://appium.io/docs/en/writing-running-appium/android/android-screen-streaming/ to install them and for more details
info AppiumDoctor 
info AppiumDoctor ###
info AppiumDoctor 
info AppiumDoctor Bye! Run appium-doctor again when all manual fixes have been applied!
info AppiumDoctor
```

## Check flutter doctor
```
$flutter doctor

Doctor summary (to see all details, run flutter doctor -v):
[✓] Flutter (Channel stable, 3.41.3, on macOS 26.2 25C56 darwin-arm64, locale en-TH)
[✓] Android toolchain - develop for Android devices (Android SDK version 36.1.0)
[✓] Xcode - develop for iOS and macOS (Xcode 26.2)
[✓] Chrome - develop for the web
[✓] Connected device (3 available)
[✓] Network resources

• No issues found!
```