# Diskey Showcase — Changelog

Public changelog of user-visible milestones and verified updates for **Diskey – Key to All Your Distractions.**

## [1.1.0.1] — Monthly Screen-Time Commitment & Controls UI Overhaul (2026-12-03)

**Highlights**
- Added the **Monthly Screen-Time Commitment** self-control feature with locked daily budgets, **3 × 10-minute weekly bonus extensions**, and monthly progress reports.
- Overhauled **Focus Controls**, **Controls Dashboard**, **App Lock** multi-select workflows, **Device Lock** safety cards, and the **Screen-Time Usage Lock** configuration dialog.

**New Features**
- **Monthly Screen-Time Commitment:** Set a daily screen-time allowance (`1h`–`4h` presets or custom) locked for the active calendar month until the 1st of next month after explicit confirmation.
- **Weekly Bonus Extension System:** Up to three confirmed +10-minute bonus extensions per weekly cycle resetting Monday at `00:00` local timezone, affecting today's budget only without changing the committed monthly target.
- **Monthly Reports & Separate Emergency Override Tracking:** Shows average daily screen time, monitored days within budget, days without monitoring access, bonus extensions consumed, and separately logged Emergency Bypass overrides.
- **Dedicated App Lock Picker:** Searchable multi-select app list with `All`, `Selected`, and `Unselected` filters, `Select All` / `Clear Selection`, live selection count, and protected system-app exclusions.

**Improvements**
- Responsive 2-row **Focus Controls** header and status badge wrapping for narrow phone displays.
- Scrollable/wrapping filter & action pills on **Controls**, distinct selected filter styling, non-blocking refresh indicator, retryable error recovery, and a clearer **System Essentials** section.
- Redesigned per-app **Screen-Time Usage Lock** modal with Quick Lockout preview-before-locking, live usage progress bar, Reset Policy explanations, clear `Mon`–`Sun` weekday toggles, warning threshold trigger-time previews, and unsaved-changes confirmation.
- Clearer **Device Lock** pre-activation anti-lockout guidance and accurate **Device Administrator** capability explanations.

**Bug Fixes**
- Fixed narrow-screen vertical wrapping of `"Focus Controls"` and horizontal pill clipping on **Controls**.
- Fixed installed-app list flickering when switching back to **Controls**.
- Prevented quick bonus actions from bypassing an active locked Monthly Commitment budget.

**Verification**
- **Unit Tests:** 21 suites, 122 automated tests passed (0 failures, 0 skipped).
- **Lint & Builds:** Android Lint, debug build, and signed release APK/AAB verification passed cleanly.
- **Physical-Device Testing:** Not executed on connected hardware in this environment (`adb devices -l` empty).

---

## [1.0.0] — Initial Public Showcase Release (2026-12-03)

- Initial public portfolio showcase, screenshots, documentation, and architectural overview of Diskey.
