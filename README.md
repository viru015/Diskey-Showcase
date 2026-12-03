# Diskey – Key to All Your Distractions.

**Diskey** is a modern, privacy-focused Android digital wellbeing application designed to help individuals manage daily screen time, reduce impulsive app switching, and build sustainable digital habits.

> **Portfolio Showcase Notice:** This public repository showcases Diskey's product design, user-facing features, and verified screenshots. The full Android source code and compiled binaries remain private and proprietary.

---

## Navigation

- [The Problem](#the-problem)
- [What Diskey Does](#what-diskey-does)
- [Application Screenshots](#application-screenshots)
- [Core Features (Implemented vs. Planned)](#core-features-implemented-vs-planned)
- [Technology Stack](#technology-stack)
- [Development Status](#development-status)
- [Documentation](#documentation)
- [Interested in Diskey?](#interested-in-diskey)
- [Developer Attribution](#developer-attribution)

---

## The Problem

Modern smartphones make constant context switching effortless. Built-in timers are often easy to dismiss mid-habit, while many wellness tools either require aggressive root workarounds, expose personal data to advertising networks, or lack clear, intentional safeguards during focused work and rest periods.

---

## What Diskey Does

Diskey operates on a **local-first** model that puts users directly in control of their device habits:

- **Tracks Screen Time Transparently:** Displays daily screen-time totals, remaining daily allowances, and per-app activity breakdowns cleanly on a unified dashboard.
- **Enforces User-Selected Boundaries:** Allows users to set focus timers, app restrictions, downtime windows, and daily per-app limits that help interrupt mindless app opening.
- **Preserves Essential Safety:** Keeps emergency calling, system navigation, and an optional daily-limited emergency bypass accessible so safety is never compromised.
- **Respects User Choice & Privacy:** Works fully offline in Guest Mode or with optional cloud backup, never embeds ad or analytics trackers, never tracks user location, and obtains explicit in-app consent before optional permissions are enabled.

---

## Application Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <strong>Highlights Dashboard</strong><br />
        <img src="screenshots/dashboard.png" alt="Diskey Highlights Dashboard" width="260" /><br />
        <sub>View daily screen time progress, quick focus lock controls, and live per-app usage activity.</sub>
      </td>
      <td align="center" width="50%">
        <strong>Focus Controls &amp; Session Timer</strong><br />
        <img src="screenshots/focus-sessions.png" alt="Diskey Focus Controls and Session Timer" width="260" /><br />
        <sub>Configure App Lock or Device Lock modes, pick focus presets, set durations, and toggle Strict Mode or emergency bypass.</sub>
      </td>
    </tr>
    <tr>
      <td align="center" width="50%">
        <strong>Navigation &amp; Digital Wellbeing Hub</strong><br />
        <img src="screenshots/navigation-drawer.png" alt="Diskey Navigation Drawer" width="260" /><br />
        <sub>Navigate cleanly across Highlights, App Limits, Approvals, Downtime, Focus Profiles, Content &amp; Safety, and Screen Time Insights.</sub>
      </td>
      <td align="center" width="50%">
        <strong>Settings &amp; Protection Defaults</strong><br />
        <img src="screenshots/settings.png" alt="Diskey Settings and Discipline Defaults" width="260" /><br />
        <sub>Customize themes, daily focus targets, session lengths, audio/notification cues, and permission health status.</sub>
      </td>
    </tr>
  </table>
</div>

### Screen-by-Screen Guide

1. **[Highlights Dashboard](screenshots/dashboard.png)** — Users check their daily screen-time target ring, remaining allowance, focus streaks, quick lock/bonus actions, and per-app activity at a glance.
2. **[Focus Controls & Session Timer](screenshots/focus-sessions.png)** — Users choose between App Lock and Device Lock, select focus presets (`Deep Work`, `Pomodoro`, `Study`, `Coding`), pick custom durations, and configure Strict Mode and daily emergency bypass limits.
3. **[Navigation Drawer](screenshots/navigation-drawer.png)** — Provides categorized access to overview dashboards, schedules, downtime controls, profiles, safety settings, and screen-time insights.
4. **[Settings & Protection Defaults](screenshots/settings.png)** — Lets users switch themes (`Light`, `Dark`, `System Default`), adjust default targets and break intervals, and monitor active protection and permission readiness.

---

## Core Features (Implemented vs. Planned)

### Implemented Functionality

- **Highlights Dashboard & Screen Time Insights:** Daily usage ring, remaining allowance indicators, per-app usage summaries, focus stability tracking, and quick lock controls.
- **App Lock, Device Lock & Focus Sessions:** Configurable session presets, custom timers, full-screen blocking shields, optional Strict Mode protections, and a capped daily emergency bypass with protected emergency dialer access.
- **Per-App Time Limits & Lockouts:** Customizable daily app budgets with configurable reset windows, quick fixed-duration lockouts, recurring/overnight schedules, and pre-limit notifications.
- **Downtime, Bedtime & Safety Controls:** Dedicated schedule presets, weekday selectors, school/work focus windows, local approval requests, and optional safety preferences.
- **Offline Guest Mode & Optional Account Backup:** Local-first offline operation with optional cloud backup, multi-device restore previews, profile display, and account deletion support.
- **Transparent Disclosures & Privacy Controls:** Clear in-app prominent disclosures with affirmative consent before optional system permissions are opened, zero ad/analytics SDKs, and no location tracking.

### Planned Functionality

- **Additional Hardware Validation:** Extended cross-device compatibility testing across varied Android manufacturer skins and battery-management policies.
- **Managed Device Policy Enhancements:** Deeper package-suspension integration tailored for dedicated/managed test environments.
- **Store Distribution Milestones:** Closed/internal testing rollout and public screenshot gallery expansion (light theme and blocking overlay views).

> See [`documentation/features.md`](documentation/features.md) for the complete user-facing feature overview.

---

## Technology Stack

| Area | Technologies |
| --- | --- |
| **Language** | Kotlin |
| **User Interface** | Jetpack Compose, Material Design 3 |
| **Local Storage** | Android Room, Preferences DataStore |
| **Background & System Integration** | Android WorkManager, Alarm Scheduling, Foreground Services, System Usage & Accessibility APIs |
| **Optional Cloud & Auth** | OAuth 2.0 (Browser Flow), Cloud Database & Auth Infrastructure, Android Keystore Encryption |
| **Testing & Quality** | JUnit, AndroidX UI / Compose Testing, Android Lint |

> See [`documentation/technology-stack.md`](documentation/technology-stack.md) for a high-level overview.

---

## Development Status

- **Current Phase:** Core application complete; undergoing release readiness, device compatibility verification, and distribution preparation.
- **Availability:** Source code and application binaries are kept private during release preparation. Please refer to [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md) for showcase usage terms.

---

## Documentation

- [`documentation/features.md`](documentation/features.md) — High-level catalog of implemented and planned user features
- [`documentation/technology-stack.md`](documentation/technology-stack.md) — High-level technical summary
- [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md) — Showcase terms and proprietary source notice

---

## Interested in Diskey?

If you're interested in using Diskey, want to discuss the project, or have collaboration opportunities, feel free to contact me directly.

> **Availability Notice:** Diskey is still under development and is not currently publicly available for download or installation.

- **Email:** [ashirvadsingh015@gmail.com](mailto:ashirvadsingh015@gmail.com)

---

## Developer Attribution

Created and maintained by **Ashirvad Singh**.  
For GitHub profile information, visit [**@viru015**](https://github.com/viru015).
