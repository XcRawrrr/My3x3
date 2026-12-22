<div align="center">

<img src="./My3x3.png" alt="My3x3 official logo" width="180">

# My3x3

### Your personal 3×3 cube, always in your pocket.

**Anytime. Anywhere. Play. Practice. Solve.**

A modern, interactive 3D cube simulator for casual players,
speedcubers, and anyone who wants to practice wherever they go.

Created by **XcCommunity** · Developed by **XcRawr**

[![Play Online](https://img.shields.io/badge/Play%20Online-My3x3-blue?style=for-the-badge&logo=googlechrome&logoColor=white)](https://my3x3.pages.dev)
[![Download APK](https://img.shields.io/badge/Download-Android%20APK-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/XcRawrrr/My3x3/releases/latest/download/My3x3.apk)

[![Latest Release](https://img.shields.io/github/v/release/XcRawrrr/My3x3?style=flat-square&label=Latest%20Release)](https://github.com/XcRawrrr/My3x3/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/XcRawrrr/My3x3/total?style=flat-square&label=Downloads)](https://github.com/XcRawrrr/My3x3/releases)
[![GitHub Stars](https://img.shields.io/github/stars/XcRawrrr/My3x3?style=flat-square)](https://github.com/XcRawrrr/My3x3/stargazers)
[![GitHub Issues](https://img.shields.io/github/issues/XcRawrrr/My3x3?style=flat-square)](https://github.com/XcRawrrr/My3x3/issues)
![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)

---

## Gameplay Preview

<img src="./cube-turns.gif" alt="My3x3 cube turning gameplay" width="600">

*Explore the interactive 3D cube and practice layer turns.*

</div>

---

## Table of Contents

- [About My3x3](#about-my3x3)
- [Play and Download](#play-and-download)
- [Features](#features)
- [Gameplay Previews](#gameplay-previews)
- [Android Requirements](#android-requirements)
- [Android Installation](#android-installation)
- [WebView Application](#webview-application)
- [Website](#website)
- [Updates](#updates)
- [Project Information](#project-information)
- [Reporting Bugs](#reporting-bugs)
- [Feature Suggestions](#feature-suggestions)
- [Open Source and Attribution](#open-source-and-attribution)
- [Credits](#credits)
- [Support the Project](#support-the-project)

---

## About My3x3

My3x3 is a personal 3D cube simulator designed to bring the
speedcubing experience to your browser and Android device.

Whether you're learning your first moves, practicing algorithms,
improving your solve times, or simply enjoying a virtual cube,
My3x3 puts a cube in your pocket wherever you go.

The project focuses on responsive controls, realistic visuals,
smooth animations, and a clean, premium interface.

No physical cube is required.

- Play directly in your browser.
- Install the Android application on Android 8.0 or newer.
- Practice at your own pace.
- Use the scramble and timer tools to practice solves.
- Enjoy an ad-free cube experience.

## Play and Download

| Platform | Access | Description |
|---|---|---|
| Web | [Play My3x3 Online](https://my3x3.pages.dev) | Play directly in your browser |
| Android | [Download APK](https://github.com/XcRawrrr/My3x3/releases/latest/download/My3x3.apk) | Install on Android 8.0 or newer |
| Releases | [View Releases](https://github.com/XcRawrrr/My3x3/releases) | Browse current and previous versions |
| Source Code | [GitHub Repository](https://github.com/XcRawrrr/My3x3) | Explore the project |

---

## Features

### Interactive 3D Cube

- Fully interactive 3×3 cube
- Realistic 3D cube rendering
- Touch and drag controls
- Smooth layer-turning animations
- Multi-touch interaction
- Camera rotation
- Speedcubing-friendly controls
- Undo and redo moves

### Speedcubing Tools

- Random cube scrambles
- Automatic cube solver
- Solve timer
- Two-hand timer controls
- Solve replay
- Move tracking
- Cube notation support

### Voice Features

- Spoken timer announcements
- Voice turn notation
- Hands-free timing assistance
- Voice settings for a more accessible experience

### Graphics and Performance

- Premium dark visual theme
- Dynamic lighting and shadows
- Glossy cube surface
- Live FPS counter
- Low Quality Mode
- Graphics quality settings

Performance may vary depending on your device, browser,
Android System WebView version, and graphics capabilities.

---

## Gameplay Previews

### Cube Turns

<div align="center">
<img src="./cube-turns.gif" alt="Animated preview of My3x3 cube turns" width="600">
</div>

See the interactive cube in action as its layers turn.

### Cube Scramble

<div align="center">
<img src="./cube-scramble.gif" alt="Animated preview of the My3x3 scramble feature" width="600">
</div>

Generate a random scramble to prepare for your next solve.

### Cube Timer

<div align="center">
<img src="./cube-timer.gif" alt="Animated preview of the My3x3 solve timer" width="600">
</div>

Practice timed solves using the built-in timer and two-hand controls.

---

## Android Requirements

| Requirement | Details |
|---|---|
| Operating system | Android 8.0 (Oreo) or newer |
| Supported versions | Android 8.0+ only |
| Application format | APK |
| Application type | WebView-based Android app |
| Packaging tool | WebToApk by Shiaho |
| Graphics | Performance depends on device capabilities |

**Android 7.1 and earlier are not supported.**

For the best experience, keep Android System WebView updated
and use a device with sufficient graphics performance for
interactive 3D rendering.

## Android Installation

### Download and install

1. Open the [latest release](https://github.com/XcRawrrr/My3x3/releases/latest).
2. Download `My3x3.apk` from the **Assets** section.
3. Open the downloaded APK.
4. If Android asks, allow your browser or file manager to
   install apps from that source.
5. Install My3x3 and launch the application.

Only download APK files from the official repository.

### Updating the Android app

1. Visit the [latest release](https://github.com/XcRawrrr/My3x3/releases/latest).
2. Check whether a newer version is available.
3. Download the latest `My3x3.apk`.
4. Open the APK and follow the Android installation prompts.

An APK can normally update an existing installation when it
uses the same application ID and signing key and has a higher
version code.

Publishing a release does not automatically install the update
on users' devices.

---

## WebView Application

The Android edition of My3x3 is a WebView-based application
packaged using **WebToApk by Shiaho**.

The app brings the web-based cube experience into an Android
application, so players can launch My3x3 from their home screen.

### How it works

- The cube interface and gameplay are built using web technologies.
- Android displays the experience through a WebView.
- The APK is distributed through GitHub Releases.
- The website is hosted separately on Cloudflare Pages.

If an APK loads the live website, deployed web changes can
appear when the app reloads the site. If the APK bundles local
web files, those changes require a new APK.

Native Android changes also require a new APK release.

---

## Website

Play My3x3 without installing an application:

**[Launch My3x3 Online](https://my3x3.pages.dev)**

The website is hosted on Cloudflare Pages and can receive
updates independently of the Android APK.

The web version is available through a compatible browser.
Performance and feature availability may vary by browser
and device.

## Updates

My3x3 is an actively evolving project.

Updates may include:

- New cube features
- Improved touch controls
- Performance optimizations
- Visual improvements
- Bug fixes
- Timer and replay improvements
- Additional customization options

### Website updates

The website receives new versions when updated builds are
successfully deployed to Cloudflare Pages.

### Android updates

New APK versions are published through GitHub Releases.

Visit the latest release to check for a newer version.
Download and install the updated APK when available.

The download link points to the latest release's
`My3x3.apk` asset, provided that the release includes
an asset with that exact filename.

Website and Android versions may be released at different times.

---

## Project Information

- **Project:** My3x3
- **Community:** XcCommunity
- **Developer:** XcRawr
- **Created:** December 13, 2026
- **Website:** https://my3x3.pages.dev
- **Repository:** https://github.com/XcRawrrr/My3x3
- **Platform:** Web and Android
- **Android support:** Android 8.0+
- **Android application:** WebView-based
- **APK packaging:** WebToApk by Shiaho
- **Hosting:** Cloudflare Pages
- **Technology:** HTML, CSS, JavaScript

## Reporting Bugs

Found a problem with the cube?

Please open an issue on the official GitHub repository.

When reporting a bug, include:

- Device model
- Android or browser version
- My3x3 version
- Steps to reproduce the problem
- Screenshots or screen recordings, if available

[Report a Bug](https://github.com/XcRawrrr/My3x3/issues/new)

## Feature Suggestions

Have an idea for a new feature?

Share your suggestions through the issue tracker.

[Suggest a Feature](https://github.com/XcRawrrr/My3x3/issues)

## Open Source and Attribution

My3x3 is an open-source project.

You are welcome to explore the source code, learn from its
implementation, and contribute.

Please preserve the original copyright notices and give
proper attribution to XcRawr and XcCommunity when
redistributing or modifying the project, subject to the
repository's license terms.

## Credits

**XcCommunity**

Created and developed by **XcRawr**.

My3x3 is an independent project created for the virtual
cube and speedcubing community.

XcCommunity is a development community established in 2024.

The project is not affiliated with or endorsed by any
commercial cube manufacturer.

Android packaging was made using **WebToApk by Shiaho**.

## Support the Project

If you enjoy My3x3:

- Star the repository
- Share the website
- Report bugs
- Suggest improvements
- Share your experience with the community

Every contribution helps improve the project.

---

<div align="center">

<img src="./My3x3.png" alt="My3x3 official logo" width="80">

### My3x3

**Play. Practice. Solve.**

[Play Online](https://my3x3.pages.dev) ·
[Download APK](https://github.com/XcRawrrr/My3x3/releases/latest/download/My3x3.apk) ·
[Releases](https://github.com/XcRawrrr/My3x3/releases) ·
[Report a Bug](https://github.com/XcRawrrr/My3x3/issues)

Made with ❤️ by **XcCommunity**

</div>
