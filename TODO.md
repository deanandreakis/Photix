# Photix: Xcode 27 Modernization TODO

Review date: 2026-12-04 (Xcode 27.2, build 27B52). Last App Store release: 2025-06-24.

Build status at review time:
- The main `Photix` scheme builds. Its only warning is "UILaunchImages has been deprecated".
- The test build (`build-for-testing`) fails.
- Xcode's build fails too, because its active scheme is `OilPaintPlusUITests`.

## Blocking: broken builds

| # | Done | Issue | Where |
|---|---|---|---|
| 1 | [x] | **Missing bridging header.** The project-level setting still points to `Photix/Photix-Bridging-Header.h`, which was deleted in commit 9719c93. The UITests target doesn't override it, so Xcode's build fails immediately. | Project-level build settings |
| 2 | [x] | **Test target doesn't compile** (20+ errors). The tests call main-actor-isolated `PhotoManager` and `DependencyContainer` methods from code that isn't on the main actor. They also call APIs that no longer exist: `FilterProcessor.applyFilter` and `FilterType.blackAndWhite`. | `PhotixTests/ImageProcessingTests.swift`, `PhotixTests/PhotixTests.swift` |
| 3 | [x] | **The Photix scheme isn't shared.** It only exists in `xcuserdata/dean_macmini.xcuserdatad`, so CI, fastlane and other machines can't see it. That scheme file is from Xcode 8 (`LastUpgradeVersion = 0800`). | `Photix.xcodeproj/xcuserdata/` |
| 4 | [x] | **Empty Run Script phase.** It runs on every build, and the build warns about it. It can be deleted. | PhotixTests target |

## Project settings that are out of date

| # | Done | Issue |
|---|---|---|
| 5 | [ ] | **The project format predates Xcode 10.** It uses `objectVersion = 46`, `compatibilityVersion = "Xcode 3.2"` and `LastUpgradeCheck = 1000`. Running Editor ▸ "Update to recommended settings" would bring in current defaults like user script sandboxing, module verifier, dead-code stripping and string catalog generation. |
| 6 | [ ] | **Swift 4.2** is still set on PhotixFilter and OilPaintPlusUITests. The other targets use Swift 5.0. None use Swift 6 or strict concurrency checking, which is why the test errors above went unnoticed in the app code. |
| 7 | [ ] | **`ENABLE_BITCODE = YES`** on the app target. Bitcode was removed in Xcode 14 and should be deleted. |
| 8 | [x] | **`VALID_ARCHS = "armv7 armv7s arm64"`** on all targets, plus **`UIRequiredDeviceCapabilities = armv7`** in the app Info.plist. 32-bit is gone; remove `VALID_ARCHS` and change the capability to `arm64` (or remove it). |
| 9 | [x] | **Obsolete code-signing settings.** These include a hardcoded `"iPhone Distribution: Dean Andreakis"` identity and a provisioning profile UUID at project level, `"iPhone Developer"` identities (now "Apple Development"), and empty `PROVISIONING_PROFILE` keys. They conflict with Automatic signing. `PhotixTests` also has an empty `DEVELOPMENT_TEAM`. |
| 10 | [x] | **Hand-written linker flags list deprecated frameworks** in `OTHER_LDFLAGS`: AddressBook, AddressBookUI, OpenGLES, CFNetwork, `-lz`, and AdSupport/StoreKit as weak links. With modules enabled these aren't needed. OpenGLES and AddressBook are deprecated. |
| 11 | [x] | **Many unused frameworks are explicitly linked.** These are CoreBluetooth, EventKit/EventKitUI, CoreTelephony, AdSupport, Social, MessageUI, SafariServices, MediaPlayer and AudioToolbox; no code was found using them. AdSupport (IDFA) without App Tracking Transparency is an App Review risk. |
| 12 | [ ] | **Leftover search paths.** `LIBRARY_SEARCH_PATHS` points to `Pods/build/...`, but CocoaPods is no longer used. `$(SDKROOT)/Developer/Library/Frameworks` in the test target is also unnecessary. |
| 13 | [ ] | **Old Objective-C build settings** at project level: `gnu++0x` / `gnu99` language standards, `CLANG_ALLOW_NON_MODULAR_INCLUDES_IN_FRAMEWORK_MODULES = YES`, and `COPY_PHASE_STRIP = YES` in Release. `SWIFT_OBJC_BRIDGING_HEADER` is set inconsistently across targets. |
| 14 | [ ] | **The app target still sets a launch image and a prefix header.** `ASSETCATALOG_COMPILER_LAUNCHIMAGE_NAME = LaunchImage` triggers the "UILaunchImages deprecated" warning, and the app already uses `LaunchScreen`. `Photix-Prefix.pch` with `GCC_PRECOMPILE_PREFIX_HEADER` is probably not needed in a Swift app. |
| 15 | [ ] | **No test target for `PhotixFilterTests/`.** The folder exists but isn't attached to any target. |
| 16 | [ ] | **PhotixFilter umbrella header** doesn't include `DNWFilterImage.h` or `DNWFilteredImageModel.h`, and the build warns about it. |

## Info.plist, entitlements and App Store requirements

| # | Done | Issue |
|---|---|---|
| 17 | [ ] | **No privacy manifest.** There's no `PrivacyInfo.xcprivacy`, which the App Store requires for "required-reason" APIs. The app uses `UserDefaults` and file modification dates (`ImageCache.swift:215`), so it needs one. |
| 18 | [ ] | **Usage descriptions for features the app doesn't use.** `NSBluetoothPeripheralUsageDescription` ("Access for Connectivity") and `NSCalendarsUsageDescription` ("Access for Scheduling") are vague and could be flagged in review. Remove them along with the frameworks. If calendar access were really used, iOS 17+ would need `NSCalendarsFullAccessUsageDescription` instead. |
| 19 | [ ] | **Possibly unneeded entitlements.** Both entitlements files have `aps-environment = development` and an empty App Groups array. No push code was found, so remove them if push isn't used. If an App Group isn't actually shared, drop that too. |
| 20 | [ ] | **Obsolete or mismatched Info.plist keys.** `CFBundleSignature` is obsolete, and the UITests plist reports version 4.1 while the app is 4.2. The plists hardcode `CFBundleShortVersionString` and `CFBundleVersion` (135), but the build settings have `CURRENT_PROJECT_VERSION = 130`. Moving to `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` would remove that drift. |
| 21 | [ ] | **Old icon and launch assets.** `AppIcon.appiconset` holds about 18 legacy per-size PNGs, including a file named `itunes_store_1024x1024 copy.png`. Current Xcode prefers a single 1024px icon (or an Icon Composer `.icon` with light, dark and tinted variants for the Liquid Glass look). The `LaunchImage.launchimage` set is unused. |
| 22 | [ ] | **Status bar settings.** `UIStatusBarHidden` with `UIViewControllerBasedStatusBarAppearance = NO` is legacy; SwiftUI uses `.statusBarHidden()`. Supporting all 4 orientations without `UIRequiresFullScreen` is fine for iPad multitasking, as long as layouts handle it (see 24). |

## Code issues relevant to the current SDK

| # | Done | Issue | Where |
|---|---|---|---|
| 23 | [ ] | **`AppDelegate` is never connected.** There's no `@UIApplicationDelegateAdaptor`, so the Home Screen quick action ("Edit Last Picture") and its appearance setup never run. | `PhotixApp.swift`, `AppDelegate.swift` |
| 24 | [ ] | **`UIScreen.main` and `UIDevice.userInterfaceIdiom` are used for layout.** This breaks with resizable windows and iPad multitasking; use `GeometryReader` or size classes instead. | `LazyFilterGrid.swift:55`, `PhotoPickerView.swift:182/243`, `FilterSelectionView.swift:263/393`, `PhotoCaptureView.swift:25` |
| 25 | [ ] | **`NavigationView` is still used** (soft-deprecated) and should become `NavigationStack`. | `PhotoPickerView`, `FilterSelectionView` (×3), `SettingsView`, `ObjectiveCBridge.swift:71` |
| 26 | [ ] | **Old `onChange(of:) { newValue in }` form** (deprecated in iOS 17). | `AdvancedCameraView:195`, `LazyFilterGrid:143`, `RealtimeFilterView:70/84`, `PhotoCaptureView:176` |
| 27 | [ ] | **Saving photos the old way.** `UIImageWriteToSavedPhotosAlbum` plus the old `PHPhotoLibrary.requestAuthorization` callback should be replaced with `PHPhotoLibrary.performChanges` / `requestAuthorization(for: .addOnly)`. That needs `NSPhotoLibraryAddUsageDescription`, which is currently missing. | `PhotoEditView.swift:117`, `FilterSelectionView.swift:640` |
| 28 | [ ] | **Combine and GCD usage** goes against the project guidelines. That's `ObservableObject`/`@Published` in 9 classes, and `DispatchQueue` in the photo extension, `ObjectiveCBridge` and `PhotoCaptureView`. Migrating to `@Observable` and async/await would also prepare the code for Swift 6. | Throughout |
| 29 | [ ] | **Deprecated and broken test code.** `UIApplication.shared.windows` is deprecated, and there's a cast from `UIView` to `UIAlertController` that always fails. | `PhotixTests.swift:41/54/57` |
| 30 | [ ] | **Tests use XCTest.** The project guidelines call for Swift Testing for unit tests. | `PhotixTests/*` |
| 31 | [ ] | **`OilPaintPlusUITests` fails: stale UI expectations.** `testFastlaneSnapshot` taps a button named `"Album"`, but the app's home screen now shows `"Choose from Library"`. The rest of the flow also hardcodes a `UIImagePickerController` structure (`tables.cells.element(boundBy: 1)`, `collectionViews["PhotosGridView"]`) that no longer matches the SwiftUI `PhotosPicker` UI. Unrelated to items 8–11; test file is unmodified since the failure is a UI drift, not a build break. | `OilPaintPlusUITests/OilPaintPlusUITests.swift:35` |

## Suggested order

1. Fix the build: items 1–4.
2. Make submission-related changes: 7, 8, 9, 11, 17, 18, 19.
3. Upgrade the project format and Swift version: 5, 6, 10, 12–16.
4. Modernize the code: 20–30.

Note: Before submitting, confirm the current App Store minimum SDK and Xcode requirements. This review didn't check rules announced after it was written.
