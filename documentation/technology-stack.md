# Diskey — Technology Stack

**Diskey – Key to All Your Distractions.**

Diskey uses a modern native Android stack chosen for fast local enforcement, offline reliability, strong on-device security, and optional cloud portability.

---

## Core Technologies Actually Used

| Technology | Category | Role in Diskey |
| --- | --- | --- |
| **Kotlin** | Language | Primary language for UI, business logic, persistence, and unit/UI tests |
| **Jetpack Compose (Material 3)** | UI Toolkit | Declarative UI across Highlights, Controls, Schedules, Settings, and Lockout screens |
| **Android SDK (API 26–37)** | Mobile Platform | Native `UsageStatsManager`, `PackageManager`, `AlarmManager`, `WorkManager`, `ForegroundService`, and `DeviceAdmin` integration |
| **Room Database** | Local Persistence | Offline SQLite storage for sessions, presets, schedules, rules, lockouts, and audit records |
| **Preferences DataStore & Android Keystore** | Settings & Security | Reactive user settings storage paired with AES-GCM hardware-backed token encryption |
| **Android Accessibility Service** | Wellbeing Enforcement | Minimal, user-consented foreground package-transition detection (`canRetrieveWindowContent="false"`, `canPerformGestures="false"`) |
| **Supabase** | Optional Cloud Backend | PostgreSQL storage with Row-Level Security, REST sync endpoints, and server-side account deletion |
| **Google OAuth 2.0 (Browser PKCE)** | Authentication | Optional sign-in and profile metadata integration via system browser / Chrome Custom Tabs |

---

## Quality & Build Tooling

- **Automated Verification:** JUnit 4 unit test suites, AndroidX / Compose UI instrumentation tests, and Android Lint static analysis.
- **Release Optimization:** R8 code shrinking, minification, and resource shrinking with release debug logging gated off.
