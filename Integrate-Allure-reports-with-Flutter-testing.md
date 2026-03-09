# integrate Allure reports with Flutter testing

## Step 1: Install the Allure Command-Line Tool 
* [Download](https://github.com/allure-framework/allure2/releases)
```
$brew install allure

$allure --version
2.37.0
```

## Step 2: Add Dependencies to Your Flutter Project
* [allure_report](https://pub.dev/packages/allure_report)
```
$flutter pub add allure_report
```

## Step 3: Configure the Test Reporter
* create file `reporter.dart` in folder `test`
```
// test/reporter.dart
import 'package:allure_report/allure_report.dart';
import 'package:test_reporter/test_reporter.dart';

TestReporter create() {
  return AllureReporter();
}

```

## Step 4: Run Your Tests
```
$flutter test
$dart run test_reporter -- flutter test
```

## Step 5: Generate and View the Allure Report 
```
$allure generate allure-results --clean -o allure-report
$allure serve allure-results/
```