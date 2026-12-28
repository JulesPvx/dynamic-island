# Dynamic Island

A live island around the camera of your Android phone. It shows music, notifications, calls, navigation, downloads, timers, voice recordings, battery, Bluetooth devices, the flashlight, and which app uses the camera or the microphone.

Android 8.0 or later. In English and French. The app is closed source: this repository is for downloads, bugs and ideas.

<p align="center">
  <img src="images/island.gif" width="380" alt="The island shows a song, a message, a route, then a call">
</p>

| Timer | Voice recorder | Flashlight |
| :---: | :---: | :---: |
| ![A timer with its buttons](images/timer.png) | ![A recording with its buttons](images/recorder.png) | ![The brightness of the flashlight](images/flashlight.png) |

| Downloads | Bluetooth | Battery |
| :---: | :---: | :---: |
| ![A download at 64%](images/download.png) | ![Headphones and their battery](images/headphones.png) | ![A phone that charges](images/charging.png) |

## Install

1. Download `app-universal-release.apk` from the [latest release](https://github.com/JulesPvx/dynamic-island/releases/latest) and open it.
2. Open the app and follow the steps. It needs:
   - **Accessibility**, to draw the island and receive its touches.
   - **Notification access**, to show messages, music, timers and recordings.
3. If Android 13 or later blocks one of them, open the system settings of the app, tap ⋮, then **Allow restricted settings**.

To update, install the new version over the old one. Your settings stay.

[Shizuku](https://shizuku.rikka.app) or root is optional. It adds a few features, like finding which app uses the camera or the microphone.

## Scripts

The app also runs Lua scripts, which add their own content to the island. Official ones are in [dynamic-island-plugins](https://github.com/JulesPvx/dynamic-island-plugins), and install from the app, in **More plugins**.

## Help

- [Report a bug](https://github.com/JulesPvx/dynamic-island/issues/new?template=bug_report.yml), with your phone model, your Android version and the steps to see it. [Search](https://github.com/JulesPvx/dynamic-island/issues) for it first.
- [Suggest a feature](https://github.com/JulesPvx/dynamic-island/issues/new?template=feature_request.yml)
- [Ask a question](https://github.com/JulesPvx/dynamic-island/discussions)
