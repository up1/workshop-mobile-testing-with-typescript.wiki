# Appium testing with iOS app
* [XCode](https://developer.apple.com/xcode/)
* [Appium](https://github.com/appium/appium)
  * [Migrate v2 to V3](https://appium.io/docs/en/latest/guides/migrating-2-to-3/)


## Step 1 :: Run flutter app to iOS Simulator
```
$flutter doctor

$flutter devices
$flutter emulators

$flutter run -d <deviceID>
$flutter run

```

List of iOS devices
```
$xcrun xctrace list devices
```

## Step 2 :: Start appium server
* [NodeJS](https://nodejs.org/en)
```
$npm install -g appium

$appium --version
3.2.1
```

Check drivers list
* [XCUITest for iOS app](https://appium.github.io/appium-xcuitest-driver/)
```
$appium driver list

✔ Listing available drivers (rerun with --verbose for more info)
- uiautomator2@7.0.0 [installed (npm)]
- xcuitest@10.26.0 [installed (npm)]
- espresso [not installed]
- mac2 [not installed]
- windows [not installed]
- safari [not installed]
- gecko [not installed]
- chromium [not installed]
```

Install XCUITest
```
$appium driver install xcuitest
$appium driver list
```

Check appium configurations for XCUITest
```
$appium driver doctor xcuitest
```

Start Appium server
```
$appium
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
  "platformName": "iOS",
  "appium:deviceName": "iPhone 17",
  "appium:platformVersion": "26.2",
  "appium:automationName": "XCUITest",
  "appium:bundleId": "com.example.ui",
  "appium:connectionRetryTimeout": 60000,
  "appium:noReset": true
}
```

Find appium:bundleId of Flutter app
* Find value of `PRODUCT_BUNDLE_IDENTIFIER` in file `ios/Runner.xcodeproj/project.pbxproj`
