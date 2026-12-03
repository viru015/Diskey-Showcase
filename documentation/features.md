# Diskey — Feature Overview

**Diskey – Key to All Your Distractions.**

This document summarizes Diskey's user-facing capabilities at a high level, distinguishing between **Implemented** features currently in the application and **Planned** future enhancements.

---

## 1. Implemented Features

### Highlights & Screen Time Tracking
- **Daily Screen Time Summary:** Visual circular progress gauge displaying daily usage, remaining screen budget, daily focus progress, and active streak counters.
- **Quick Controls:** One-tap actions to start immediate device locks, grant short time bonuses, or jump straight into focus presets.
- **App Activity Breakdown:** Per-app usage totals showing allowed, limited, and blocked statuses clearly.

### Focus Sessions & Lock Modes
- **App Lock Mode:** Blocks only user-selected distracting applications during an active session.
- **Device Lock Mode:** Restricts non-essential applications during deep focus or bedtime windows while preserving Phone and Emergency calling.
- **Session Presets & Custom Timers:** Built-in presets (`Deep Work`, `Pomodoro`, `Study`, `Coding`) alongside quick durations (`15m`–`90m`) and custom lengths.
- **Strict Mode & Emergency Bypass:** Optional lock against casual cancellation paired with a daily-limited 60-second emergency bypass (`3/day`) for urgent access.

### App Limits, Fixed Lockouts & Schedules
- **Per-App Daily Limits:** Configurable daily limits with support for midnight, custom-time, or rolling 24-hour reset schedules and pre-limit warning alerts.
- **Quick App Lockouts:** Temporary lockouts (`15m`, `30m`, `1h`, `2h`, `4h`, or custom duration) with live countdown displays.
- **Recurring & Overnight Downtime:** Weekday-based schedules for bedtime, study, and school/work hours.

### Approvals, Safety & Accessibility Transparency
- **Approvals & Access Requests:** Structured local request workflow and optional parent/access PIN protection for non-strict sessions.
- **Prominent Disclosure & Affirmative Consent:** Explicit in-app disclosure modal explaining what foreground transition information is used and why, requiring affirmative user agreement before opening system Accessibility settings.
- **No Content Inspection:** Window content retrieval and gesture automation remain disabled; Diskey checks foreground package changes only to enforce user-configured blocks and does not read messages, passwords, or screen text.

### Account Modes & Optional Cloud Backup
- **Offline Guest Mode:** Full core focus, screen-time, and restriction capabilities without creating an account or sending data online.
- **Optional Cloud Sync & Restore:** Sign-in support for backing up personal preferences, focus profiles, schedules, session summaries, and multi-device restore previews, with user-initiated account deletion.

### Themes & Customization
- **Material 3 Themes:** Persistent support for `Light`, `Dark`, and `System Default` themes alongside customizable focus targets, break durations, sound cues, and notifications.

---

## 2. Planned Features

- **Expanded Multi-OEM Testing:** Additional verification across diverse Android OEM battery-optimization and background-execution environments.
- **Managed Device Policy Support:** Optional package-suspension enhancements for dedicated/managed Android test devices.
- **Public Distribution & Expanded Gallery:** Wider closed/internal testing channels and additional light-mode / active-lockout UI captures.
