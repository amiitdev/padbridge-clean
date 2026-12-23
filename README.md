# PadBridge Clean

A cleaner, phone-first UI build of **[PadBridge](https://github.com/spundone/padbridge)** — turn an Android phone into a Bluetooth **trackpad, keyboard, TV remote, air mouse and gamepad** for Windows, macOS, Linux, Android TV and more.

This repository contains the complete Android source code for the **Clean UI** build, tuned for narrow phone screens, dark AMOLED displays and large system font scales.

<p align="center">
  <img src="docs/clean-ui/clean-trackpad.png" width="32%" alt="Clean trackpad screen">
  <img src="docs/clean-ui/clean-keyboard.png" width="32%" alt="Clean keyboard screen with big keys and trackpad">
</p>

## ✨ What's changed in this Clean build

| Area | Improvement |
|---|---|
| **Theme** | Pure-black AMOLED dark surfaces with PadBridge's clean blue palette by default, instead of muddy wallpaper-derived colors. |
| **Cleaner chrome** | Removed the duplicate top bar on Trackpad and Keyboard tabs; AOD / dim mode moved into the compact ⋮ menu. |
| **Bottom navigation** | Custom compact bottom bar with single-line labels — no more "Trackpa / d" wrapping at large font scales. |
| **Big keyboard** | Phone layout (10 columns, large keys) is the default in portrait, with taller keys and larger key labels. |
| **Keyboard space** | Removed the empty "Suggestions appear as you type" strip; shortcut/media rows are off by default and still available in settings. |
| **Trackpad** | Full-size pad with a clean single-line gesture hint and less visual clutter. |
| **Responsive layout** | App-level font-scale cap so a 1.3× system font scale or narrow logical width doesn't break layouts. |
| **Gboard mic / voice typing** | The phone-keyboard field is now a normal text field (no password-style variation, no incognito flag), so Gboard's **microphone, voice typing and suggestions** work. |

## 📱 Features

- **Trackpad** — click, tap-and-drag, two-finger scroll with momentum, pinch/rotate, multi-finger gestures, edge scroll, optional click buttons.
- **Keyboard** — Gboard/SwiftKey phone-keyboard mode or full on-screen keyboard with real key-down/up, six layouts, resizable height, Windows/macOS/Linux labels.
- **Remote** — TV-style D-pad with Android TV, Apple TV, Mac, PC and presentation profiles.
- **Air mouse** — gyroscope pointer control with tap-to-click and scroll strip.
- **Gamepad** — standard, racing, first-person, third-person and retro presets with haptics.
- **Always-on dim mode (AOD)** and **full-display edge-to-edge** input modes.
- **No server or PC app required** — uses Android's built-in Bluetooth HID Device profile (Android 9+).

## 📦 Download

Grab the ready-to-install APK from the **[Releases](../../releases/latest)** page.

> Package: `dev.padbridge` · Version: `1.10.0` · Min Android: 9 (API 28)

## 🛠 Build from source

Requirements: JDK 17+, Android SDK with platform 37 and build-tools 37 installed.

```bash
export ANDROID_HOME="$HOME/Android/Sdk"
./gradlew :app:assembleGithubStandardRelease
```

The APK is written to:

```
app/build/outputs/apk/githubStandard/release/app-github-standard-release.apk
```

Install on a connected phone:

```bash
adb install -r app/build/outputs/apk/githubStandard/release/app-github-standard-release.apk
```

## 🧑‍💻 Source map

- `app/src/main/java/dev/padbridge/ui/` — Compose UI (theme, navigation, connect, trackpad/keyboard screens, settings)
- `app/src/main/java/dev/padbridge/TrackpadView.kt` — custom Canvas trackpad and gestures
- `app/src/main/java/dev/padbridge/KeyboardView.kt` — on-screen keyboard layouts and rendering
- `app/src/main/java/dev/padbridge/ImeCaptureView.kt` — bridges Gboard/phone keyboard input to Bluetooth HID
- `app/src/main/java/dev/padbridge/HidManager.kt` — Bluetooth HID device registration and reports

## 🙏 Credits & License

Based on **[spundone/padbridge](https://github.com/spundone/padbridge)**, licensed under the **Apache License 2.0**. See [LICENSE](LICENSE) and [PRIVACY.md](PRIVACY.md).

Clean UI changes by **[amiitdev](https://github.com/amiitdev)**.
