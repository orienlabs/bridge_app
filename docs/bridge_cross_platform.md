# Bridge: Installation & Platform Guide

Bridge connects your smartwatch and smartphone across platforms (notifications, health sync, media controls, remote camera, and file management). Visit [olabs.app/bridge](https://olabs.app/bridge) for an overview and [FAQ](https://olabs.app/bridge/faq.html).

## Install by Device Combination

Install Bridge on **both** your smartwatch and your smartphone using the links below. Keep both apps on the same/latest release so they can pair and sync properly.

| Combination | Watch App | Phone App |
| :--- | :--- | :--- |
| **Android Watch (Wear OS) + iPhone** | **Production:** [Google Play](https://play.google.com/store/apps/details?id=com.orienlabs.bridge.wear)<br>**Testing:** [Play Open Testing](https://play.google.com/apps/testing/com.orienlabs.bridge.wear) / [APK Releases](https://github.com/orienlabs/bridge_app/releases) | **Production:** [App Store](https://apps.apple.com/app/id6744608555)<br>**Testing:** [TestFlight](https://testflight.apple.com/join/cNQxMjAu) |
| **Android Watch (Wear OS) + Android Phone** | **Production:** [Google Play](https://play.google.com/store/apps/details?id=com.orienlabs.bridge.wear)<br>**Testing:** [Play Open Testing](https://play.google.com/apps/testing/com.orienlabs.bridge.wear) / [APK Releases](https://github.com/orienlabs/bridge_app/releases) | **Production:** [Google Play](https://play.google.com/store/apps/details?id=com.orienlabs.bridge.wear)<br>**Testing:** [Play Open Testing](https://play.google.com/apps/testing/com.orienlabs.bridge.wear) / [APK Releases](https://github.com/orienlabs/bridge_app/releases) |
| **Apple Watch (watchOS) + Android Phone** | **Production:** [App Store](https://apps.apple.com/app/id6744608555) *(or search Bridge in the watch App Store for Family Setup)*<br>**Testing:** [TestFlight](https://testflight.apple.com/join/cNQxMjAu) *(not supported on Family Setup watches)* | **Production:** [Google Play](https://play.google.com/store/apps/details?id=com.orienlabs.bridge.wear)<br>**Testing:** [Play Open Testing](https://play.google.com/apps/testing/com.orienlabs.bridge.wear) / [APK Releases](https://github.com/orienlabs/bridge_app/releases) |

> [!NOTE]
> - **Open Testing:** Play Store testing uses the open testing track (`https://play.google.com/apps/testing/com.orienlabs.bridge.wear`) for both Android phone and Wear OS watch, and TestFlight (`https://testflight.apple.com/join/cNQxMjAu`) is open to join directly - no email request is needed.
> - **APK Sideloading:** Download Android phone and Wear OS APKs directly from the [GitHub Releases page](https://github.com/orienlabs/bridge_app/releases). For ADB sideload steps on Wear OS, see the [ADB installation guide](guides/install-via-adb.md).

## Minimum OS Requirements

| Device | Minimum OS | Notes |
| :--- | :--- | :--- |
| **Android Phone** | Android 8.0+ (API 26+) | Health Connect requires Android 9.0+ (Play Store) or Android 14+ (built-in). |
| **Wear OS Watch** | Wear OS 2.0+ (API 26+) | Health Data Sync requires Wear OS 3.0+ (API 30+); Wear OS 4.0+ recommended. |
| **iPhone (iOS)** | iOS 15.0+ | Keep Bluetooth Sharing and Background App Refresh enabled. |
| **Apple Watch (watchOS)** | watchOS 9.6+ | Family Setup watches must install from the on-watch App Store (TestFlight is unsupported). |

## Need Help?

- Check the [Bridge FAQ](https://olabs.app/bridge/faq.html) or [Compatibility Matrix](https://olabs.app/bridge/compatibility/).
- Use the in-app feedback option, or email [bridge@olabs.app](mailto:bridge@olabs.app).
