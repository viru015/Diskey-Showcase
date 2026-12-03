# Diskey — Development Overview

**Diskey – Key to All Your Distractions.**

This document provides a high-level overview of Diskey's engineering architecture, data flow, and real development challenges solved during the build. Specific internal source modules, database schemas, and private endpoints are intentionally excluded.

---

## High-Level Architecture

Diskey is organized around a **local-first, layered Android architecture** that keeps all core focus, screen-time, and restriction capabilities operational completely offline while supporting optional encrypted cloud backup for signed-in accounts.

```mermaid
flowchart LR
    UI["Jetpack Compose UI (Highlights, Controls, Schedules, Settings)"] --> State["Session, Restriction & Screen-Time Coordinators"]
    State --> LocalDB["Local Persistence (Room Database & Preferences DataStore)"]
    State --> OSServices["Android Platform Integrations (Usage Access, Alarms, Foreground Service, Consented Accessibility)"]
    State --> Auth["Optional Browser OAuth 2.0 + PKCE"]
    Auth --> Cloud["Optional Cloud Backup & Sync (Row-Level Security)"]
```

### Key Architectural Pillars

1. **Local Data Management:**
   - Core focus history, restriction rules, lockout schedules, daily usage counters, and user preferences persist locally on-device using structured SQLite storage (Room) and Preferences DataStore.
   - Because enforcement reads exclusively from local state, focus sessions and app blocks remain immediate even without network connectivity.
2. **App Restriction Functionality:**
   - During active focus sessions, scheduled downtime windows, or exhausted daily app budgets, Diskey evaluates foreground app transitions against user-configured rules.
   - Essential device functions—including Phone and Emergency calling—remain exempted and protected while blocked distracting apps trigger Diskey's full-screen blocking interface or protective overlay.
3. **Authentication & Cloud Integration:**
   - **Guest Mode** requires zero account creation and transmits no data off the device.
   - When users explicitly opt into **Google Sign-In**, authentication runs through a **Browser OAuth 2.0 + PKCE** flow using Chrome Custom Tabs / the system browser rather than storing passwords on-device.
   - Profile metadata (name, email, avatar URL) and personal wellbeing settings/schedules can optionally synchronize to a cloud backend with strict per-user data isolation and atomic restore previews.
4. **Security & Privacy Integration:**
   - Network communication enforces HTTPS-only transport, local session tokens reside in Android Keystore hardware-backed storage excluded from OS backups, and sensitive permissions require explicit in-app disclosure and user consent.

---

## Real Engineering Challenges & Solutions

| Challenge Encountered | Root Cause / Constraint | Engineering Resolution |
| --- | --- | --- |
| **On-device Google Credential Manager re-auth failures** | Native Credential Manager interactive sign-in repeatedly aborted with account re-authentication cancellations across device states. | Migrated Google authentication to a clean **Browser OAuth 2.0 + PKCE** flow, resolving sign-in reliability while also removing unnecessary Google Identity / Play Services SDK bloat. |
| **Emergency Dialer escape edge case during Device Lock** | Allowing users to reach the Emergency Dialer while Device Lock was active could leave a path to bypass lockout when exiting back to the launcher. | Introduced dedicated dialer/in-call state tracking alongside multi-layer launcher re-entry detection so emergency calling works uninterrupted while exiting returns directly to Device Lock. |
| **Background Activity Launch (BAL) & OEM throttling** | Android background launch restrictions and aggressive OEM battery managers can delay standard blocking activities launched from background services. | Combined explicit user-granted blocking overlays with active foreground session notifications, exact/inexact alarm scheduling, and background recovery checks after process restarts or device reboots. |
| **Process death & session recovery consistency** | App kills or device reboots mid-session risk clearing active timers or losing strict lockout expiry states. | Implemented authoritative startup recovery against persisted local state and timestamped lockout deadlines so active focus sessions and lockouts survive restarts accurately. |
| **Play Protect & policy compliance hardening** | Combining Accessibility, Overlay, and Device Admin triggers strict security scrutiny on Android. | Implemented a prominent in-app Accessibility Disclosure gating every settings entry point, disabled window-content reading and gesture automation (`canRetrieveWindowContent="false"`, `canPerformGestures="false"`), completely removed Location features/permissions, enforced release R8 shrinking, and gated debug logs out of release builds. |
