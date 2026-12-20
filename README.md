# VicoSU 1.1.0 — Native Android project

Credit: **Developed by vico.tek · TikTok**

## Target profile
- Android 15
- ARM64 device
- Kotlin + Jetpack Compose
- English default / French toggle

## Implemented
- Native dashboard with dark glass-inspired Compose UI
- Local `su -c id` root availability check (prompts the installed root manager)
- Installed manager package detection for the standard KernelSU package ID and Magisk package ID
- Read-only module inventory from `/data/adb/modules` and `module.prop` when root is granted
- Module enabled/disabled status display based on the presence of the `disable` marker
- English/French UI toggle

## Deliberate limits
- One Click Root is a status/compatibility check, not an exploit runner.
- No Dirty Frag, privilege-escalation exploit, boot image patching, bootloader changes, module installation/removal/toggling, or arbitrary command execution.
- KernelSU Next may use a different manager package ID depending on its build. Package detection is best-effort; the `su` identity check is the authoritative root check.
- Module metadata formats can vary. Treat this inventory as best-effort, read-only information.

## Build
Open this directory in Android Studio, use JDK 17 and Android SDK 35, sync Gradle, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
Expected debug APK: `app/build/outputs/apk/debug/app-debug.apk`.

The current execution environment does not include a verified Android SDK/Gradle build, so this archive is source code and has not been represented as a compiled APK.
