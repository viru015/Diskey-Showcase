# Diskey — Key to All Your Distractions.

**Diskey** is a local-first Android digital wellbeing, screen-time awareness, and focus enforcement application designed to help users build consistent digital discipline without intrusive ads, behavioral trackers, or unnecessary permissions.

> **Portfolio Showcase Notice:** This public repository is a **portfolio presentation showcase** for **Diskey** (`v1.0` archival milestone, signed evaluation APK `v1.2.0.3`, development paused). It hosts documentation, privacy-redacted screenshots, a walkthrough video, and signed evaluation APKs under GitHub Releases. Diskey's complete source code, Gradle build configuration, signing keystores, backend implementations, and App Bundles (`AAB`) remain proprietary in a separate private repository and are **not** published here. See [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md) for terms.

---

## Download & Installation (`v1.2.0.3` Latest)

- **Latest Release:** [**Diskey v1.2.0.3**](https://github.com/viru015/Diskey-Showcase/releases/tag/v1.2.0.3)
- **Direct Signed APK Download:** [**Download `Diskey-v1.2.0.3.apk`** (`2.17 MiB` / `2,273,305` bytes)](https://github.com/viru015/Diskey-Showcase/releases/download/v1.2.0.3/Diskey-v1.2.0.3.apk)
- **Application ID:** `com.viru.lockin`
- **Version Name / Version Code:** `1.2.0.3` / `5`
- **Supported Android Versions:** Android 8.0+ (`minSdk 26`, `targetSdk 37`)
- **APK SHA-256 Checksum:** `D4E3844759C7D1258B8B3282AA39C782AE779F4F4F4BA137221EED39AF293A27`

### Installation Instructions
1. Download **`Diskey-v1.2.0.3.apk`** from the [Diskey v1.2.0.3 release page](https://github.com/viru015/Diskey-Showcase/releases/tag/v1.2.0.3).
2. Verify the downloaded SHA-256 checksum matches `D4E3844759C7D1258B8B3282AA39C782AE779F4F4F4BA137221EED39AF293A27` (`sha256sum` / `Get-FileHash`).
3. Allow **Install unknown apps** when prompted and install `Diskey-v1.2.0.3.apk`, or install over USB with:
   ```powershell
   adb install -r Diskey-v1.2.0.3.apk
   ```
4. Launch **Diskey**, choose **Continue with Google** or **Continue as Guest**, and grant the requested permissions (`Usage Access`, `Display over other apps`, `Notifications`, and optional `Accessibility Service` after reviewing the in-app Prominent Disclosure).

> **Sideloading & Google Play Protect Notice:** Direct browser or messaging APK installs requesting `BIND_ACCESSIBILITY_SERVICE` (used strictly for user-configured app restriction enforcement) may show an Android / Google Play Protect sideloading prompt while official Play Protect review / Google Play distribution is pending. Never disable Play Protect; use the verified checksum above or install locally via `adb install -r Diskey-v1.2.0.3.apk`.

---

## Navigation

- [Download & Installation (`v1.2.0.3` Latest)](#download--installation-v1203-latest)
- [Project Introduction](#project-introduction)
- [The Problem Statement](#the-problem-statement)
- [Main Features](#main-features)
- [Application Screenshots](#application-screenshots)
- [Demo Video](#demo-video)
- [Technology Stack](#technology-stack)
- [Documentation](#documentation)
- [Current Development Status](#current-development-status)
- [Developer Attribution](#developer-attribution)

---

## Project Introduction

**Diskey** pairs honest daily screen-time tracking with multi-layered, commitment-driven app and device restrictions on Android. Users can operate **100% offline in Guest Mode** or optionally sign in with Google for encrypted multi-device cloud backup and restore.

---

## The Problem Statement

Most built-in screen-time timers can be dismissed with a single tap whenever temptation strikes, while many third-party blockers rely on invasive permissions, heavy background polling, or ad/analytics SDKs. Conversely, overly rigid lockers risk locking users out of essential phone calls or emergency tools.

Diskey addresses this gap by combining:
- **Commitment-based boundaries** (Monthly Screen-Time Commitments, Weekly Always Blocked Commitments, and Strict Mode sessions that cannot be casually canceled mid-run).
- **Resilient background enforcement** designed to stay active even after leaving the app or swiping it from Recent Apps, without sacrificing battery efficiency.
- **Built-in anti-lockout safeguards** keeping Phone, Emergency Dialer, Launcher, Keyboard, System UI, Installer, and Permission Controller always accessible alongside capped Emergency Access windows.

---

## Main Features

- **Always Blocked Apps with Weekly Commitment:** Select distracting apps that stay blocked independently of Focus Sessions, App Lock, Daily Limits, or Scheduled Downtime. Initial setup is configurable once per account, then editing locks strictly to Sundays (`00:00–23:59` local time) with Monday `00:00` weekly cycles and capped **3 × 60s single-app Emergency Access** per week.
- **Monthly Screen-Time Commitment & Weekly Bonus System:** Lock a committed daily screen-time budget (`1h`–`4h` or custom `30m`–`12h`) through the end of the calendar month, paired with up to **3 × 10-minute weekly bonus extensions** resetting Mondays and factual monthly adherence reports.
- **App Lock & Device Lock Focus Modes:** Choose distracting apps via a dedicated multi-select picker (`All`, `Selected`, `Unselected`, `Select All`, `Clear Selection`, live count badges) or engage full-device **Device Lock** while preserving essential phone and emergency functionality.
- **Daily App Limits & Fixed Lockouts:** Configure per-app daily allowances (Midnight, Custom Time, or Rolling 24-hour reset windows) with warning thresholds, or trigger immediate timed app lockouts (`15m`–`4h` or custom).
- **Scheduled Downtime & Approvals Queue:** Recurring weekday Bedtime and Study/Work schedules, optional local Parent Access PIN for non-strict Device Lock sessions, and `"Ask for more time"` approval logging.
- **Screen-Time & Focus Analytics:** Daily screen-time ring progress, 7-day device usage chart, per-app usage breakdown, and Focus Stability Index metrics tracking completions, interceptions, and emergency bypasses.
- **Strict Privacy & Guest Mode:** Works 100% offline without an account; zero ad SDKs, zero behavioral trackers, zero location permissions, and an explicit Prominent Disclosure modal before users grant optional system permissions.

> Full feature catalog: [`documentation/features.md`](documentation/features.md)

---

## Application Screenshots

> Actual Android screenshots captured from Diskey (personal account fields redacted for privacy).

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <strong>Highlights Dashboard</strong><br /><br />
      <a href="screenshots/highlights-dashboard.png">
        <img src="screenshots/highlights-dashboard.png" alt="Diskey Highlights Dashboard" width="250" />
      </a><br /><br />
      <sub>Live daily screen-time progress ring, committed vs. remaining daily budget, focus streak, quick lock controls, and today's app activity list.</sub>
    </td>
    <td align="center" width="50%" valign="top">
      <strong>Focus Controls &amp; Session Timer</strong><br /><br />
      <a href="screenshots/focus-controls.png">
        <img src="screenshots/focus-controls.png" alt="Diskey Focus Controls and Session Timer" width="250" />
      </a><br /><br />
      <sub>Configure App Lock or Device Lock modes, select focus presets (Deep Work, Pomodoro, Study, Coding), customize durations, and toggle Strict Mode or 60s Emergency Bypass.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <strong>Navigation Drawer</strong><br /><br />
      <a href="screenshots/navigation-drawer.png">
        <img src="screenshots/navigation-drawer.png" alt="Diskey Navigation Drawer" width="250" />
      </a><br /><br />
      <sub>Access Highlights, App Limits &amp; Controls, Approvals, Always Blocked (Weekly), Downtime, Device Lock, Focus Profiles, Screen Time &amp; Stats, and Analytics.</sub>
    </td>
    <td align="center" width="50%" valign="top">
      <strong>Settings &amp; Protection Status</strong><br /><br />
      <a href="screenshots/settings.png">
        <img src="screenshots/settings.png" alt="Diskey Settings and Protection Status" width="250" />
      </a><br /><br />
      <sub>Manage Light/Dark/System themes, discipline defaults, sound/notification preferences, and live system permission &amp; enforcement status.</sub>
    </td>
  </tr>
</table>

---

## Demo Video

A full **4m 46s Android physical-device screen recording** demonstrates Diskey v1.0 end to end—including Highlights & Monthly Screen-Time Commitment, App Lock selection, Always Blocked Weekly Commitment surviving removal from Recent Apps, Strict Device Lock with Phone dialer safeguards, 60-second Emergency Bypass, Time Request Approvals, and Activity & Focus Analytics.

- **Watch / Download Walkthrough Video:** [`demo/diskey-final-demo.mp4`](demo/diskey-final-demo.mp4) (`48.63 MiB` H.264/AAC presentation copy prepared from the original `121.85 MiB` hardware screen recording)
- **Timestamped Walkthrough Guide:** [`demo/README.md`](demo/README.md)

---

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Language & UI** | Kotlin, Jetpack Compose, Material Design 3 |
| **Android Platform** | Android SDK (API 26–37), Usage Stats, Accessibility Service, WorkManager, AlarmManager, Foreground Service, Device Admin |
| **Local Persistence & Security** | Local SQLite (Room), Preferences DataStore, Android Keystore (AES-GCM) |
| **Optional Cloud & Auth** | Browser OAuth 2.0 + PKCE (Google Sign-In), Cloud PostgreSQL with Row-Level Security |
| **Verification Tooling** | JUnit 4, AndroidX Instrumentation Tests, Android Lint, R8 Release Shrinking |

> Stack summary: [`documentation/technology-stack.md`](documentation/technology-stack.md)

---

## Documentation

- [`documentation/features.md`](documentation/features.md) — Implemented features and deferred enhancements
- [`documentation/technology-stack.md`](documentation/technology-stack.md) — Core Android, persistence, and cloud stack
- [`documentation/development-overview.md`](documentation/development-overview.md) — High-level architecture and engineering challenges solved
- [`documentation/security-and-privacy.md`](documentation/security-and-privacy.md) — Permission transparency, privacy design, and security practices
- [`demo/README.md`](demo/README.md) — Walkthrough video chapter index
- [`CHANGELOG.md`](CHANGELOG.md) — Public milestone history
- [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md) — Showcase notice and proprietary rights

---

## Current Development Status

- **Status:** **Version 1.0 — Development Paused (Archived)**
- **Milestone Notes:** Core digital wellbeing, focus sessions, monthly and weekly commitment systems, background restriction persistence across Recents removal, and hardware walkthrough verification are preserved in this final v1.0 archive; future feature expansion is deferred.
- **Repository Separation:** This public showcase repository (`Diskey-Showcase`) intentionally contains portfolio documentation, redacted screenshots, and the walkthrough video only. The complete source-code repository remains private.

---

## Developer Attribution

- **Developer:** Ashirvad Singh ([**@viru015**](https://github.com/viru015))
- **Contact:** [ashirvadsingh015@gmail.com](mailto:ashirvadsingh015@gmail.com)
- **Copyright:** © 2026 Ashirvad Singh. All rights reserved. See [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md).
