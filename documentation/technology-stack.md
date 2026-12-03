# Diskey — Technology Stack

**Diskey – Key to All Your Distractions.**

Diskey uses a modern native Android stack chosen for fast local enforcement, offline reliability, strong on-device security, and optional cloud portability.

---

## Core Technologies Actually Used

| Technology | Category | Role in Diskey |
| --- | --- | --- |
| **Language & UI** | Kotlin, Jetpack Compose (Material 3) | Declarative UI across Highlights, Controls, Schedules, Settings, Analytics, and Lockout screens |
| **Android Platform** | Android SDK (API 26–37) | Native Usage Stats, PackageManager, AlarmManager, WorkManager, Foreground Services, and Device Admin integration |
| **Local Persistence** | Room Database | Offline SQLite storage for sessions, presets, schedules, rules, lockouts, commitments, and audit records |
| **Settings & Security** | Preferences DataStore & Android Keystore | Reactive user preferences paired with hardware-backed AES-GCM encrypted token storage |
| **Accessibility Guard** | Android Accessibility Service | Minimal, user-consented foreground package-transition detection with window-content inspection and gesture performance disabled |
| **Optional Cloud Backend** | Supabase (PostgreSQL RLS + Edge Functions) | Optional isolated multi-device cloud backup and server-side account deletion |
| **Authentication** | Google OAuth 2.0 (Browser PKCE) | Optional sign-in and profile metadata integration via system browser / Chrome Custom Tabs |

---

## Quality & Build Tooling

- **Automated Verification:** JUnit 4 unit test suites, AndroidX / Compose UI instrumentation tests, and Android Lint static analysis.
- **Release Optimization:** R8 code shrinking, minification, and resource shrinking with release debug logging gated off.
