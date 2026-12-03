# Diskey – Key to All Your Distractions.

**Diskey** is a local-first Android digital wellbeing and app-restriction application built with **Kotlin**, **Jetpack Compose**, **Room**, and **Supabase**. It helps users measure screen time honestly, enforce intentional focus sessions and daily app budgets, and build healthier digital habits without intrusive ads, trackers, or unnecessary data collection.

> **Portfolio & Showcase Notice:** This public repository contains Diskey's product documentation, verified UI screenshots, public release notes, and compiled evaluation APKs (`v1.2.0.1`). Diskey's application source code, backend configuration, and signing keys remain proprietary and private (never published here). See [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md) for terms.

---

## Navigation

- [Project Introduction](#project-introduction)
- [Download & Installation](#download--installation)
- [Application Screenshots](#application-screenshots)
- [Demo Video](#demo-video)
- [Features (Implemented vs. Planned)](#features-implemented-vs-planned)
- [Technology Stack](#technology-stack)
- [Development Overview](#development-overview)
- [Known Android Platform Limitations](#known-android-platform-limitations)
- [Challenges & Engineering Work](#challenges--engineering-work)
- [Releases & Public Changelog](#releases--public-changelog)
- [Project Status](#project-status)
- [Documentation](#documentation)
- [Contact](#contact)

---

## Project Introduction

### The Problem Diskey Addresses
Standard phone screen-time timers are easy to dismiss mid-habit, while many third-party blocker apps rely on invasive permissions, heavy background polling, or third-party ad/analytics SDKs. Users trying to focus often lose momentum to constant context switching—or struggle to balance strict lockouts with emergency phone access.

### What Diskey Does & Who Benefits
- **What it does:** Diskey monitors local device usage via official Android APIs, enforces user-configured **Always Blocked Weekly Commitments**, **App Lock**, **Device Lock**, **Monthly Screen-Time Commitments**, **Daily Limits**, **Focus Sessions**, and **Scheduled Downtime**, and offers optional multi-device **Cloud Backup & Sync** alongside a 100% offline **Guest Mode**.
- **Who benefits:** Students, engineers, professionals, and anyone looking for reliable, privacy-respecting boundaries around distracting apps while preserving emergency calling and transparent control over permissions.

---

## Download & Installation

- **Latest Public Release:** [Diskey v1.2.0.1 (`versionCode 3`)](https://github.com/viru015/Diskey-Showcase/releases/tag/v1.2.0.1)
- **Direct APK Download:** [`app-release.apk` (v1.2.0.1 · 2.15 MiB / 2,256,903 bytes)](https://github.com/viru015/Diskey-Showcase/releases/download/v1.2.0.1/app-release.apk)
- **Package ID:** `com.viru.lockin` (`minSdk 26` / Android 8.0+, `targetSdk 37`)
- **APK SHA-256:** `C195390A693FF4D0EF868D34BD70C76759BEF6551A2CC7821C8361A257FFECD6`

### Installation Instructions
1. Download **`app-release.apk`** from the [`Diskey v1.2.0.1` release](https://github.com/viru015/Diskey-Showcase/releases/tag/v1.2.0.1).
2. Verify the downloaded SHA-256 checksum matches `C195390A693FF4D0EF868D34BD70C76759BEF6551A2CC7821C8361A257FFECD6`.
3. Install on Android 8.0+ (allow **Install unknown apps** for your browser/file manager if prompted, or install over USB with `adb install -r app-release.apk`).
4. Launch **Diskey**, choose **Continue with Google** or **Continue as Guest**, and grant the requested permissions (`Usage Access`, `Display over other apps`, `Notifications`, and optional `Accessibility Service` after reviewing the in-app disclosure).

> **Sideloading & Google Play Protect Notice:** Because Diskey declares Android's `BIND_ACCESSIBILITY_SERVICE` solely for user-configured restriction enforcement and is distributed via APK outside Google Play while Play Protect appeal/internal testing is pending, some Android devices may show a sideloading warning. Installing via local `adb install` avoids internet-sideloading warnings.

---

## Application Screenshots

> Actual Android screenshots captured from Diskey (personal account details redacted for privacy).

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <strong>Highlights Dashboard</strong><br /><br />
      <a href="screenshots/dashboard.png">
        <img src="screenshots/dashboard.png" alt="Diskey Highlights Dashboard" width="250" />
      </a><br /><br />
      <sub>Monitor daily screen-time progress toward your goal ring, check remaining budget and streaks, use quick lock or bonus controls, and review per-app usage activity.</sub>
    </td>
    <td align="center" width="50%" valign="top">
      <strong>Focus Controls &amp; Session Timer</strong><br /><br />
      <a href="screenshots/focus-sessions.png">
        <img src="screenshots/focus-sessions.png" alt="Diskey Focus Controls and Session Timer" width="250" />
      </a><br /><br />
      <sub>Configure App Lock or Device Lock modes, select focus presets (Deep Work, Pomodoro, Study, Coding), set custom durations, and toggle Strict Mode or 60s Emergency Bypass.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <strong>Navigation Drawer</strong><br /><br />
      <a href="screenshots/navigation-drawer.png">
        <img src="screenshots/navigation-drawer.png" alt="Diskey Navigation Drawer" width="250" />
      </a><br /><br />
      <sub>Quickly navigate between Overview (Highlights, App Limits, Approvals), Schedules &amp; Controls (Downtime, Device Lock, Focus Profiles, Safety), and Screen Time Insights.</sub>
    </td>
    <td align="center" width="50%" valign="top">
      <strong>Settings &amp; Discipline Defaults</strong><br /><br />
      <a href="screenshots/settings.png">
        <img src="screenshots/settings.png" alt="Diskey Settings and Protection Status" width="250" />
      </a><br /><br />
      <sub>Switch between Light, Dark, and System Default themes, set daily focus targets and session/break defaults, configure audio/notification cues, and check Accessibility enforcement status.</sub>
    </td>
  </tr>
</table>

---

## Demo Video

> **Walkthrough Video Coming Soon:** A recorded application demo video has not been published yet.

When available, this section will feature a **1–2 minute Android walkthrough** demonstrating Diskey's Highlights dashboard, Controls and app restriction setup, active Focus Sessions, Scheduled Downtime, and Settings/account controls. View the planned recording outline in [`demo/README.md`](demo/README.md).

---

## Features (Implemented vs. Planned)

### Implemented Features
- **Always Blocked Apps with Weekly Commitment *(v1.2.0.1)*:** Select apps that stay blocked at all times—independently of Focus Sessions, App Lock, Daily Limits, and Scheduled Downtime. Modifications are restricted exclusively to the **Sunday editing window** and lock upon confirmation until next Sunday, while Monday at `00:00` (in the anchored local timezone, resistant to timezone shifts and clock rollbacks) resets **3 × 60-second app-scoped weekly Emergency Access** activations and records confirmation, emergency, and weekly reset histories.
- **Monthly Screen-Time Commitment & Weekly Bonus System *(v1.1.0.1)*:** Lock in a personal daily screen-time budget (`1h`–`4h` or custom `30m`–`12h`) for the current calendar month with explicit confirmation, 3 × 10-minute weekly bonus extensions resetting every Monday at `00:00` local timezone, factual monthly progress reports, and separate emergency override tracking.
- **App Lock & Device Lock *(v1.1.0.1)*:** Dedicated multi-select App Lock picker (`All`, `Selected`, `Unselected`, `Select All`, `Clear Selection`) for distracting apps, plus Device Lock safety panels safeguarding Phone, Emergency Dialer, Launcher, Keyboard, Installer, and Permissions.
- **Screen-Time Monitoring:** On-device usage summaries and per-app activity breakdowns via official Android usage APIs.
- **Daily Application Limits & Screen-Time Usage Lock *(v1.1.0.1)*:** Structured per-app configuration dialog featuring quick lockout duration previews (`15m`–`4h` or custom), daily usage progress tracking, Reset Policy explanations (midnight, custom hour, or rolling 24h), `Mon`–`Sun` weekday toggles, warning threshold previews, Strict Mode Lockout, Scheduled Lockouts, and Block during Focus & App Lock.
- **Focus Controls & Scheduled Downtime *(v1.1.0.1)*:** Responsive narrow-screen Focus Controls layout, presets, custom timers, recurring bedtime/study schedules, and ongoing foreground timer notifications.
- **Strict Mode & Emergency Bypass:** Optional lock preventing early cancellations, balanced by a capped daily 60-second emergency bypass (`3/day`) tracked separately from weekly bonus extensions.
- **Guest Mode & Google Sign-In:** 100% offline Guest Mode or optional **Google Sign-In** via **Browser OAuth 2.0 + PKCE**.
- **Google Profile Integration & Cloud Backup:** Displays synced Google profile name and cached circular avatar (preserving custom names), with optional row-level isolated Supabase backup, restore preview, and self-service account deletion.
- **Prominent Accessibility Disclosure:** In-app modal requiring explicit user agreement before opening Android Accessibility Settings (`canRetrieveWindowContent="false"`, `canPerformGestures="false"`).

### Planned / Pending Work
- **Multi-OEM Hardware & UI Validation:** Extended physical-device testing across additional manufacturer ROMs (Xiaomi, Realme, Samsung, Pixel).
- **Device Owner Package Suspension:** Deferred OS-level icon suspension (`DevicePolicyManager`) for dedicated managed test devices.
- **Google Play Store Distribution & Demo Video:** Google Play Internal/Closed Testing rollout and recording a 1–2 minute walkthrough video ([`demo/README.md`](demo/README.md)). *(Purchase Approval and web/SafeSearch switches are local preference previews.)*

> Detailed catalog: [`documentation/features.md`](documentation/features.md)

---

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Language & UI** | Kotlin, Jetpack Compose, Material Design 3 |
| **Android Platform** | Android SDK (API 26–37), Usage Stats, Accessibility Service, WorkManager, AlarmManager, Foreground Services, Device Admin |
| **Local Storage & Crypto** | Room Database (SQLite), Preferences DataStore, Android Keystore (AES-GCM) |
| **Cloud & Auth *(Optional)*** | Supabase (PostgreSQL Row-Level Security, REST Sync, Edge Functions), Google OAuth 2.0 (Browser PKCE Flow) |
| **Verification** | JUnit 4, AndroidX / Compose UI Tests, Android Lint, R8 Release Shrinking |

> High-level stack summary: [`documentation/technology-stack.md`](documentation/technology-stack.md)

---

## Development Overview

- **Application Architecture:** Local-first reactive Android architecture where UI screens observe state coordinators backed directly by local Room and DataStore persistence.
- **Local Data Management:** All sessions, schedules, restriction rules, and audit logs save locally first so timers and blocks work cleanly offline.
- **Cloud Integration & Authentication:** Optional Google Sign-In uses **Browser OAuth 2.0 + PKCE**, encrypts session tokens with Android Keystore, and synchronizes user-scoped backup snapshots under PostgreSQL Row-Level Security.
- **App Restriction & Privacy:** Consented foreground package-transition checks detect blocked apps without reading screen content, messages, passwords, or keystrokes, while disabling location permissions and third-party ad/analytics SDKs.

> Deep dive: [`documentation/development-overview.md`](documentation/development-overview.md) and [`documentation/security-and-privacy.md`](documentation/security-and-privacy.md)

---

## Challenges & Engineering Work

- **Credential Manager Re-auth Failures → Browser OAuth + PKCE Migration:** Replaced Android Credential Manager authentication (which triggered repeated `[16] Account reauth failed` errors on physical hardware) with Browser OAuth 2.0 + PKCE, eliminating unnecessary auth SDK dependencies and improving sign-in reliability.
- **Device Lock vs. Emergency Dialer Safety:** Closed bypass paths between the Emergency Dialer and Device Lockout screen by combining active call checks with launcher re-entry detection so emergency calling stays protected while exits re-lock immediately.
- **OEM Background Restrictions & Process Restarts:** Paired foreground session services, alarm/WorkManager fallbacks, startup recovery checks, and user-granted blocking overlays to handle OEM background activity restrictions reliably.
- **Permission Minimization & Policy Hardening:** Removed all Location features/permissions, enforced HTTPS-only transport, disabled window-content inspection in Accessibility metadata (`canRetrieveWindowContent="false"`), gated release debug logs, and added mandatory Prominent Disclosure consent before opening system settings.

---

## Known Android Platform Limitations

- **Accessibility & Overlay Consent Dependency:** In standard Android mode, continuous 24/7 and session enforcement relies on Android Accessibility Service and Overlay (`SYSTEM_ALERT_WINDOW`) permissions. If a user revokes those permissions in Android Settings or boots into OS Safe Mode, Android prevents any non-system app from blocking launches.
- **OEM Background Restrictions:** Aggressive manufacturer battery savers (Xiaomi, Realme, Oppo, Vivo, Samsung) may throttle background workers or delayed alarms unless Diskey is excluded from battery optimization.
- **Play Protect Sideloading Prompts:** Direct browser/messaging APK installs requesting Accessibility permissions may trigger Play Protect sideload warnings outside Google Play; local `adb install` avoids that prompt.

---

## Releases & Public Changelog

- **Current Version:** **Diskey `v1.2.0.1` (`versionCode 3`)** ([Release Notes & APK](https://github.com/viru015/Diskey-Showcase/releases/tag/v1.2.0.1) · [Direct `app-release.apk` Download](https://github.com/viru015/Diskey-Showcase/releases/download/v1.2.0.1/app-release.apk) · [`CHANGELOG.md`](CHANGELOG.md))
- **Distribution Policy:** Compiled signed release APKs are attached to **Diskey-Showcase** GitHub Releases for evaluation, while application source code, signing keys, and backend configurations remain private.

---

## Project Status

- **Status:** Core features (including `v1.2.0.1` Always Blocked Weekly Commitment and `v1.1.0.1` Monthly Screen-Time Commitment) implemented and verified via automated unit tests (`22` suites, `127` tests passing), lint, and release APK/AAB verification; physical multi-OEM hardware QA and Google Play Internal Testing preparation remain ongoing.
- **License & Ownership:** Proprietary software (Copyright © 2026 Ashirvad Singh); public showcase documentation, changelog, release notes, screenshots, and compiled evaluation APKs under [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md).

---

## Documentation

- [`CHANGELOG.md`](CHANGELOG.md) — Public versioned release history (`v1.2.0.1`, `v1.1.0.1`, `v1.0.0`)
- [`documentation/features.md`](documentation/features.md) — Implemented vs. planned feature breakdown
- [`documentation/technology-stack.md`](documentation/technology-stack.md) — Core Android, persistence, and cloud stack
- [`documentation/development-overview.md`](documentation/development-overview.md) — High-level architecture and engineering challenges
- [`documentation/security-and-privacy.md`](documentation/security-and-privacy.md) — Security controls, permissions disclosure, and honest APK threat model
- [`demo/README.md`](demo/README.md) — Planned demonstration walkthrough
- [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md) — Showcase terms and proprietary source notice

---

## Contact

If you're interested in using Diskey, discussing the project, or exploring collaboration opportunities, feel free to contact me.

- **Developer:** Ashirvad Singh ([**@viru015**](https://github.com/viru015))
- **Email:** [ashirvadsingh015@gmail.com](mailto:ashirvadsingh015@gmail.com)
