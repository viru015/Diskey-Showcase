# Diskey Showcase — Changelog

Public changelog of user-visible milestones and verified updates for **Diskey – Key to All Your Distractions.**

## [1.2.0.1] — Always Blocked Apps with Weekly Commitment (2026-12-03)

**Highlights**
- Added **Always Blocked Apps with Weekly Commitment** for continuous 24/7 app restrictions independent from Focus Sessions, App Lock, Device Lock, Daily Limits, and Monthly Commitment budgets.
- Attached the verified signed release APK (`com.viru.lockin`, `versionName 1.2.0.1`, `versionCode 3`) to GitHub Releases.

**New Features**
- **Sunday-Only Editing & Weekly Commitment Lock:** Dedicated Always Blocked screen with app icons, search, `All`/`Selected`/`Unselected` filters, `Select All`/`Clear Selection`, upcoming commitment preview, explicit confirmation lock, and Monday–Saturday read-only protection.
- **Monday 00:00 Weekly Reset & Timezone Safeguards:** Anchored to configured local timezone with monotonic clock protection so timezone switches or clock rollbacks do not open extra editing windows or multiply quotas.
- **3/Week App-Scoped Emergency Access (60s):** Up to three 60-second single-app emergency accesses per week with explicit confirmation, live countdown notification, automatic restriction restoration, and full edit/emergency/reset history logs.
- **Clear Precedence & Essential-App Protection:** Diskey and critical system components (Phone, Emergency Dialer, Launcher, System UI, Keyboard, Installer, Permission Controller) stay protected from selection and lockout; Always Blocked enforces above Focus Session bypasses and Daily Limits.

**Improvements**
- Fixed narrow-screen `+10m Bonus` wrapping on the Highlights dashboard.
- Improved Monthly Commitment detail hierarchy (Committed Base vs. Today's Bonus vs. Effective Budget) and Session History mode/interruption badges.
- Added manual Refresh action with non-blocking progress feedback to the App Lock picker.

**Verification**
- **Unit Tests:** `22` suites, `127` automated tests passed (`0` failures, `0` errors, `0` skipped).
- **Lint & Signed Build:** Android Lint, `assembleRelease`, and `apksigner` certificate verification passed (`com.viru.lockin`, `versionCode 3`, `versionName 1.2.0.1`).
- **Physical-Device Testing:** Not executed on attached hardware in this environment (`adb devices -l` empty).

---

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
