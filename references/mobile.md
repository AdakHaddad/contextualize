# Mobile projects

For iOS (Swift/UIKit/SwiftUI), Android (Kotlin/Jetpack Compose), React Native, Flutter, and cross-platform frameworks.

## Consider

- app lifecycle, background/foreground, state restoration;
- navigation: stack, tab, modal, deep links, universal links;
- platform APIs: permissions, sensors, camera, location, biometrics;
- offline-first: local DB (SQLite, Realm, CoreData), sync, conflict resolution;
- push notifications: APNs, FCM, background execution;
- binary size, startup time, memory, battery;
- app store requirements: privacy manifests, ATT, Play Integrity;
- native bridge: JSI, Pigeon, platform channels, FFI.

## Evidence classes (never conflate)

| Evidence | Establishes | Does not establish |
|---|---|---|
| Source inspection | intended logic | device behavior, permissions |
| Unit tests | isolated logic | platform integration |
| UI tests (XCUITest, Espresso, Detox) | user flows on simulator/emulator | real device, all OS versions |
| Device farm (Firebase, BrowserStack) | matrix of devices/OS | your specific user conditions |
| Instruments / Profiler / Perfetto | CPU, memory, energy, frames | production performance |
| Crash reporting (Sentry, Crashlytics) | crash rates, stack traces | root cause without reproduction |
| Store metrics | install, retention, ratings | why users churn |

State which class each claim rests on. Never infer real-device behavior from simulator alone. Never claim startup time without measuring on target hardware.

## Platform-specific notes

- **iOS**: entitlements, Info.plist, Swift concurrency, actors, mainactor isolation.
- **Android**: manifest, Gradle, Jetpack libraries, coroutines, lifecycle awareness.
- **React Native**: new architecture (Fabric, TurboModules), Hermes, CodeGen.
- **Flutter**: Dart AOT, engine, platform views, plugin communication.
