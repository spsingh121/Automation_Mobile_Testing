# Android Mobile UI Automation (Appium + Java)

Collection of standalone Java automation scripts built with Appium, Selenium, and TestNG to drive and verify core Android emulator apps (`Calculator`, `Dialer`, and `ApiDemos`).

## Overview

This repository demonstrates hands-on Android UI test automation against a local Appium server (`http://127.0.0.1:4723/wd/hub`) and Android emulator (`emulator-5554`), including element inspection via `adb logcat` + Appium Inspector and automated interactions using `AppiumBy` locators (`id`, `accessibilityId`, and `xpath`).

## Scripts Included

| Script | Target App (`appPackage` / `appActivity`) | Flow Automated |
| :--- | :--- | :--- |
| [`calculator.java`](calculator.java) | `com.android.calculator2` / `.Calculator` | Taps `5 + 4 =` and asserts the result equals `"9"` |
| [`apidemos.java`](apidemos.java) | `com.example.android.apis` / `.ApiDemos` | Navigates `App → Alarm → Alarm Service` and taps `start_alarm` |
| [`dialer.java`](dialer.java) | `com.android.dialer` / `.DialtactsActivity` | Opens the dial pad, taps voicemail, `0`, `8`, `dial`, and `End Call` |

All scripts belong to `package sp;`.

## Tech Stack

- **Language:** Java
- **Mobile Automation:** Appium Java Client (`AndroidDriver`, `AppiumBy`), Selenium (`DesiredCapabilities`)
- **Assertions:** TestNG (`org.testng.Assert`)
- **Target Device:** Android Studio Emulator (`emulator-5554`) + ADB
- **Bundled Libraries (`lib/`):** Local JARs including Selenium Server `4.17.0`, Appium Java Client (`9.1.0` / `7.0.0`), Guava `33.0.0-jre`, OkHttp `3.11.0`, and ByteBuddy `1.14.11`

## Prerequisites

- JDK installed and configured in IntelliJ IDEA or Eclipse
- Android Studio with an Android Emulator (`emulator-5554`)
- ADB (`android-tools` / Android SDK Platform-Tools) on your `PATH`
- Appium Server running locally on `http://127.0.0.1:4723/wd/hub`
- Appium Inspector (optional, recommended for verifying locators)

## Setup & Running Locally

### 1. Start the emulator and Appium server

1. Open Android Studio and launch the emulator (`emulator-5554`).
2. Verify ADB sees the device:
   ```bash
   adb devices
   ```
3. Start your local Appium server listening on `http://127.0.0.1:4723/wd/hub`.

### 2. Inspect target app activity (if adapting for another app)

```bash
# Capture logcat output while launching the target app on the emulator
adb logcat > logfile.txt
```

Stop capture with `Ctrl + C`, then search `logfile.txt` for `"for activity"` to confirm the app's `appPackage` and `appActivity` values. You can verify locators interactively in Appium Inspector using those desired capabilities.

### 3. Configure dependencies and run in your IDE

1. Clone this repository and open it in IntelliJ IDEA or Eclipse.
2. Place the `.java` files inside a source package folder matching `package sp;` (or adjust the package declaration).
3. Add the required JARs from `lib/` as a project/global library in your IDE (**avoid adding both `java-client-7.0.0.jar` and `java-client-9.1.0.jar` together** to prevent classpath conflicts).
4. Run `calculator.java`, `apidemos.java`, or `dialer.java` against the running emulator.

## Challenges, Known Issues & Lessons Learned

- **Fragile binary dependency management:** Dependencies are currently committed as raw JARs inside `lib/`, including overlapping versions (`java-client-7.0.0.jar` alongside `java-client-9.1.0.jar` / `java-client-9.1.0-all.jar`). Migrating to Maven (`pom.xml`) or Gradle is the top refactor priority so builds are reproducible and classpath conflicts are eliminated.
- **Leftover assertion in `apidemos.java` and `dialer.java`:** Both scripts currently retain a copied assertion checking `com.android.calculator2:id/result` for `"9"` from the calculator test. Those should be replaced with app-specific assertions (alarm state / dialer call state).
- **Appium 1.x URL & capabilities:** Scripts use the legacy `/wd/hub` endpoint and `MobileCapabilityType`; migrating to Appium 2 (`http://127.0.0.1:4723` + `UiAutomator2Options`) is planned for modern compatibility.

## Roadmap

- [x] Working standalone scripts for Calculator, ApiDemos, and Dialer
- [x] Structured documentation, `.gitignore`, and MIT license
- [ ] Replace leftover Calculator assertions in `apidemos.java` and `dialer.java` with proper state checks
- [ ] Migrate raw `lib/` JARs to Maven (`pom.xml`) or Gradle
- [ ] Convert `main()` scripts into structured TestNG `@Test` classes with `@BeforeMethod` / `@AfterMethod` teardown
- [ ] Upgrade capabilities to Appium 2 `UiAutomator2Options`

## License

Released under the [MIT License](LICENSE).
