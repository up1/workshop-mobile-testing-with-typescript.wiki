# Fix errors of Appium 3

## 1. After installed driver `uiautomator2` and `xcuitest`
* Cannot load modules xxx

For xcuitest
* Goto `~/.appium/node_modules/appium-xcuitest-driver`
```
$npm i @appium/support
```


For uiautomator2
* Goto `.appium/node_modules/appium-uiautomator2-driver`
```
$npm i appium-uiautomator2-driver
```

Start appium
```
$appium driver doctor xcuitest
$appium driver doctor uiautomator2

$appium
```