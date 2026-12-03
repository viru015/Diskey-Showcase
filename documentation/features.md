# Diskey — Feature Overview

**Diskey – Key to All Your Distractions.**

This document outlines Diskey's capabilities for end users and portfolio reviewers, clearly distinguishing **Implemented** features from **Planned / Preview** items.

---

## 1. Implemented Features

### Always Blocked Apps with Weekly Commitment *(v1.0 Archive)*
- **Always-On App Blocking:** Select distracting apps that stay restricted independently of Focus Sessions, App Lock, Device Lock, Daily Limits, and Scheduled Downtime, with persistent background App Guard enforcement even when Diskey is swiped away from Android Recent Apps.
- **One-Time Initial Setup, Sunday Editing & Read-Only Weekdays:** Supports a one-time initial configuration per account, after which modifications open exclusively during Sunday in the configured local timezone, lock upon confirmation, and render read-only Monday–Saturday.
- **Monday 00:00 Weekly Reset & 3/Week Emergency Access:** Weekly reset boundary resets **3 × 60-second app-scoped Emergency Access** activations while preserving committed Always Blocked apps, protecting essential system apps, and logging confirmation diffs, emergency activations, and weekly resets.

### Monthly Screen-Time Commitment & Weekly Bonus System *(v1.1.0.1)*
- **Calendar-Month Self-Control Budget:** Lock in a daily screen-time budget (`1h`, `2h`, `3h`, `4h`, or custom `30m`–`12h`) through explicit confirmation until the 1st of the following calendar month.
- **Weekly Bonus Extensions (`3 × 10m`):** Receive up to three +10-minute bonus extensions per weekly cycle (resetting every Monday at `00:00` local timezone) applied to the current day only without permanently altering the monthly committed allowance.
- **Monthly Progress Report:** Summarizes average daily screen time, monitored days within budget, monitoring-unavailable days, total bonus extensions used, and separate Emergency Bypass overrides.

### App Lock & Device Lock
- **App Lock & Dedicated Picker:** Multi-select App Lock picker with search, `All` / `Selected` / `Unselected` filter pills, `Select All` / `Clear Selection`, and protected essential-app safeguards.
- **Device Lock:** Restricts all non-essential third-party applications during deep focus or bedtime sessions while clearly outlining always-accessible essentials (Phone calls, Emergency Dialer, Launcher, Keyboard, Installer) and recovery options.

### Screen-Time Monitoring & Highlights
- **Daily Screen-Time Dashboard:** Displays real daily screen time alongside a circular progress indicator, remaining daily budget, focus minutes today, and streak tracking.
- **Per-App Activity List:** Surfaces installed applications with today's usage duration and clear status indicators (`Allowed`, `Limited`, `Blocked`, or system-protected).

### Daily Application Limits & Fixed Lockouts
- **Per-App Daily Limits:** Assign custom daily screen-time budgets per app using midnight, custom-time, or rolling 24-hour reset windows, with pre-limit warning alerts.
- **Fixed-Duration App Lockouts:** Lock individual apps immediately (`15m`, `30m`, `1h`, `2h`, `4h`, or custom duration) with live countdowns preserved across app restarts and reboots.

### Focus Sessions & Strict Mode
- **Focus Sessions:** Built-in focus presets (`Deep Work`, `Pomodoro`, `Study`, `Coding`), customizable timers, and ongoing foreground timer notifications.
- **Strict Mode:** Prevents pausing, canceling, or loosening restrictions mid-session until completion or scheduled expiration.
- **Emergency Bypass:** Controlled **60-second** emergency unlock capped at a strict daily allowance (`3/day`) so urgent tasks remain reachable without breaking discipline.

### Scheduled Downtime & Approvals
- **Scheduled Downtime:** Bedtime and School/Study time presets with `S M T W T F S` weekday selectors and protected essential apps.
- **Local Approvals & Access Code:** Local `"Ask for more time"` request queue and an optional 4–6 digit access code for non-strict Device Lock sessions.

### Accounts, Profile Sync & Guest Mode
- **Guest Mode:** 100% offline local-first operation without requiring sign-in or sending any personal data to servers.
- **Google Sign-In (Browser OAuth + PKCE):** Optional sign-in using Google through the system browser / Chrome Custom Tabs.
- **Google Profile Integration:** Displays the signed-in profile name, email (locally), and cached circular avatar across the header, drawer, dashboard, and settings, preserving custom display names unless refreshed.
- **Cloud Backup & Synchronization:** Optional multi-device cloud backup and restore previews (with conflict checks and deletion sync) plus self-service in-app and web account deletion.

### Accessibility Transparency & Theme Personalization
- **Prominent Accessibility Disclosure:** Explicit in-app modal detailing foreground package-change detection (`canRetrieveWindowContent="false"`, `canPerformGestures="false"`) and requiring affirmative user consent before opening system settings.
- **Themes & Defaults:** Persistent `Light`, `Dark`, and `System Default` themes, daily focus targets, default session/break durations, sound cues, and notifications.

---

## 2. Deferred / Pending Items *(Development Paused at v1.0)*

- **Expanded Multi-OEM Hardware Validation:** Further testing across additional manufacturer battery and background execution policies beyond initial Realme hardware and API 37 emulator runs.
- **Device Owner Package Suspension:** Deferred OS-level icon suspension (`DevicePolicyManager`) for dedicated managed devices.
- **Content & Safety Filter Previews:** Purchase Approval and web/SafeSearch preference switches are local UI/preference previews rather than active VPN or Play billing interceptors.
- **Google Play Store Distribution:** Play Console testing/store distribution remains deferred while development is paused (a full physical-device walkthrough video is now published in [`demo/diskey-final-demo.mp4`](../demo/diskey-final-demo.mp4)).
