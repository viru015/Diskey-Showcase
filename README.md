# Diskey – Key to All Your Distractions.

**Diskey** is a local-first Android digital wellbeing and app-restriction application built with **Kotlin**, **Jetpack Compose**, **Room**, and **Supabase**. It helps users measure screen time honestly, enforce intentional focus sessions and daily app budgets, and build healthier digital habits without intrusive ads, trackers, or unnecessary data collection.

> **Portfolio Showcase Notice:** This repository showcases Diskey's user experience, engineering design, verified screenshots, and a signed development preview APK. The complete application source code remains in a separate private repository.

---

## Navigation

- [Project Introduction](#project-introduction)
- [Application Screenshots](#application-screenshots)
- [Features (Implemented vs. Planned)](#features-implemented-vs-planned)
- [Technology Stack](#technology-stack)
- [Development Overview](#development-overview)
- [Challenges & Engineering Work](#challenges--engineering-work)
- [Try Development Preview APK](#try-development-preview-apk)
- [Project Status & Demo](#project-status--demo)
- [Documentation](#documentation)
- [Contact](#contact)

---

## Project Introduction

### The Problem Diskey Addresses
Standard phone screen-time timers are easy to dismiss mid-habit, while many third-party blocker apps rely on invasive permissions, heavy background polling, or third-party ad/analytics SDKs. Users trying to focus often lose momentum to constant context switching—or struggle to balance strict lockouts with emergency phone access.

### What Diskey Does & Who Benefits
- **What it does:** Diskey monitors local device usage via official Android APIs, enforces user-configured **App Lock**, **Device Lock**, **Daily Limits**, **Focus Sessions**, and **Scheduled Downtime**, and offers optional multi-device **Cloud Backup & Sync** alongside a 100% offline **Guest Mode**.
- **Who benefits:** Students, engineers, professionals, and anyone looking for reliable, privacy-respecting boundaries around distracting apps while preserving emergency calling and transparent control over permissions.

---

## Application Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <strong>Highlights Dashboard</strong><br />
        <img src="screenshots/dashboard.png" alt="Diskey Highlights Dashboard" width="260" /><br />
        <sub>Daily screen-time gauge, remaining allowance, quick lock/bonus actions, and live per-app activity.</sub>
      </td>
      <td align="center" width="50%">
        <strong>Focus Controls &amp; Session Timer</strong><br />
        <img src="screenshots/focus-sessions.png" alt="Diskey Focus Controls and Session Timer" width="260" /><br />
        <sub>Switch between App Lock and Device Lock, choose presets, configure custom durations, and toggle Strict Mode or 60s Emergency Bypass.</sub>
      </td>
    </tr>
    <tr>
      <td align="center" width="50%">
        <strong>Navigation Drawer</strong><br />
        <img src="screenshots/navigation-drawer.png" alt="Diskey Navigation Drawer" width="260" /><br />
        <sub>Structured access to Highlights, App Limits &amp; Controls, Approvals, Downtime, Focus Profiles, Safety, and Screen Time Insights.</sub>
      </td>
      <td align="center" width="50%">
        <strong>Settings &amp; Discipline Defaults</strong><br />
        <img src="screenshots/settings.png" alt="Diskey Settings and Protection Status" width="260" /><br />
        <sub>Manage themes, daily focus targets, session/break lengths, notification cues, and permission status.</sub>
      </td>
    </tr>
  </table>
</div>

1. **[Highlights Dashboard](screenshots/dashboard.png)** — Tracks daily screen time toward a configured goal ring, surfaces focus streaks, provides quick lock/bonus pills, and lists per-app usage statuses.
2. **[Focus Controls & Session Timer](screenshots/focus-sessions.png)** — Lets users configure App Lock vs. Device Lock sessions, pick presets (`Deep Work`, `Pomodoro`, `Study`, `Coding`), set timers, and enable Strict Mode or emergency bypass allowances.
3. **[Navigation Drawer](screenshots/navigation-drawer.png)** — Connects overview dashboards, schedules, downtime controls, profiles, and insights in a unified Material 3 navigation hierarchy.
4. **[Settings & Protection Defaults](screenshots/settings.png)** — Allows users to switch `Light` / `Dark` / `System Default` themes, adjust daily defaults, and inspect Accessibility and restricted-app protection status.

---

## Features (Implemented vs. Planned)

### Implemented Features
- **App Lock & Device Lock:** Block selected distracting apps or all non-essential apps while explicitly safeguarding Phone and Emergency calling.
- **Screen-Time Monitoring:** On-device usage summaries and per-app activity breakdowns via official Android usage APIs.
- **Daily Application Limits & Fixed Lockouts:** Configurable per-app daily usage caps (midnight, custom, or rolling 24h resets) and quick fixed-duration lockouts persisted across restarts.
- **Focus Sessions & Scheduled Downtime:** Presets, custom timers, recurring bedtime/study schedules, weekday masks, and ongoing foreground timer notifications.
- **Strict Mode & Emergency Bypass:** Optional lock preventing early cancellations, balanced by a capped daily 60-second emergency bypass (`3/day`).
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

## Try Development Preview APK

> **Not an Official Google Play Release:** Diskey is currently under active development and is **not** available on the Google Play Store. A signed development preview APK is attached to the Showcase [Releases](https://github.com/viru015/Diskey-Showcase/releases) page for demonstration and evaluation only.

- **Important Installation Notes:**
  - Direct APK sideloads (especially via messaging apps or browsers) may trigger Android / Google Play Protect warnings because Diskey declares `BIND_ACCESSIBILITY_SERVICE`. Do **not** disable Google Play Protect.
  - Review every requested permission and Diskey's in-app disclosure carefully before enabling optional permissions.
  - Always verify the **SHA-256 checksum** published on the Release page before installing.

---

## Project Status & Demo

- **Status:** Core features implemented and verified via automated unit/lint/release checks; hardware OEM QA and Google Play Internal Testing preparation remain in progress.
- **Demo Video Plan:** [`demo/README.md`](demo/README.md) documents the planned 1–2 minute walkthrough sequence (no video uploaded yet).

---

## Documentation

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
