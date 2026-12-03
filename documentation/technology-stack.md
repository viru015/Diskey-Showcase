# Diskey — Technology Stack

**Diskey – Key to All Your Distractions.**

Diskey is built using modern native Android technologies focused on responsiveness, battery efficiency, local-first reliability, and strong user privacy.

---

## Platform & UI

| Component | Technology | Role |
| --- | --- | --- |
| **Language** | Kotlin | Primary application language across UI, domain logic, and persistence |
| **UI Toolkit** | Jetpack Compose + Material Design 3 | Declarative, adaptive interface supporting Light, Dark, and System Default themes |
| **Platform Target** | Android SDK (Android 8.0+) | Native mobile execution without cross-platform runtime overhead |

## Local Storage & State Management

| Component | Technology | Role |
| --- | --- | --- |
| **Structured Database** | Android Room (SQLite) | Offline persistence of focus sessions, presets, schedules, and restriction rules |
| **Lightweight Preferences** | Jetpack Preferences DataStore | Reactive storage for themes, onboarding choices, targets, and user consents |
| **Secure Local Storage** | Android Keystore (AES-GCM) | Hardware-backed encryption for sensitive local session credentials |

## Background Processing & System APIs

| Component | Technology | Role |
| --- | --- | --- |
| **Reliable Work Scheduling** | Android WorkManager & AlarmManager | Offline sync retry queues, scheduled downtime triggers, and lockout expirations |
| **Active Session Lifecycle** | Android Foreground Services | Reliable session countdowns and clear ongoing user notifications |
| **Wellbeing & Enforcement** | Android Usage Stats & Accessibility APIs | Local screen-time reporting and minimal, consented foreground app transition detection |

## Optional Cloud Services & Quality Assurance

| Component | Technology | Role |
| --- | --- | --- |
| **Authentication** | OAuth 2.0 Browser Flow | Optional standards-based user sign-in without handling user passwords directly |
| **Cloud Backup** | Managed PostgreSQL + Row-Level Security | Optional per-user backup and restore snapshots isolated per authenticated account |
| **Automated Testing & Lint** | JUnit, AndroidX / Compose UI Tests, Lint | Unit, UI, and static analysis verification across core workflows |
