# Diskey — Security & Privacy Overview

**Diskey – Key to All Your Distractions.**

Diskey is built around privacy minimization, user transparency, and strict credential isolation. This high-level summary describes the security controls built into the application as well as honest boundaries users and reviewers should understand.

---

## 1. Local-First Data Minimization

- **Offline Guest Mode:** Diskey's core screen-time analytics, focus timers, schedules, and app limits operate 100% locally without sign-in or network requests.
- **No Ad Networks or Behavioral Trackers:** Diskey contains no third-party advertising SDKs, data brokers, or behavioral telemetry frameworks.
- **No Location Tracking:** Diskey declares no location permissions and collects no GPS or location history.
- **User-Controlled Cloud Sync:** Cloud backup is strictly optional for signed-in accounts, and daily usage summaries sync only when explicitly opted in by the user.

---

## 2. Authentication & Credential Protection

- **Standards-Based Browser OAuth 2.0 + PKCE:** Optional Google sign-in executes inside Chrome Custom Tabs / the system browser so user credentials never pass through Diskey's UI.
- **No Privileged Secrets in Client Code:** The Android application contains no Supabase service-role secrets, no OAuth client secrets, and no release keystore credentials. Runtime checks explicitly reject privileged key formats if misconfigured during development.
- **Encrypted Local Token Storage:** Authenticated session tokens are encrypted locally via **Android Keystore (AES-GCM)** and excluded from Android Auto Backup and device-to-device data extraction rules.
- **Per-User Cloud Isolation & Account Deletion:** Optional cloud records are isolated per authenticated user via server-enforced Row-Level Security, and users can permanently delete their cloud account both in-app and online.

---

## 3. Sensitive Android Permissions & Prominent Disclosure

- **Accessibility Service (`Diskey Focus Guard`):**
  - Used exclusively for digital wellbeing and user-configured app restriction enforcement—never declared as a disability accessibility tool (`isAccessibilityTool` remains false).
  - Configured with minimal privileges: window-content inspection (`canRetrieveWindowContent`) and gesture performance (`canPerformGestures`) are explicitly disabled.
  - Evaluates only foreground package transitions in real time on-device; Diskey **does not** read screen text, messages, OTPs, passwords, or keystrokes.
  - Every UI path leading to Android Accessibility Settings displays an explicit **Prominent Disclosure** dialog requiring affirmative **Agree & Continue** consent before leaving the app.
- **Other Consented Permissions:**
  - *Usage Access*: Local screen-time analytics and foreground daily limit enforcement.
  - *Display Over Other Apps*: Displays Diskey's protective shield during active blocks or lockouts.
  - *Optional Device Admin*: Strictly minimal anti-tamper deterrent with zero data-wipe or password-reset policies; users can revoke it anytime outside active Strict sessions.

---

## 4. Network & Release Build Hardening

- **Strict HTTPS Transport:** Cleartext HTTP traffic is disabled at the manifest and network-security-config levels (`usesCleartextTraffic="false"`), trusting only standard system Certificate Authorities.
- **Release Logging Restrictions & Shrinking:** Debug logging is disabled in release builds, and release builds enable R8 code shrinking, minification, and resource shrinking.

---

## 5. Honest Security & Reverse-Engineering Disclosure

- **Client APK Transparency:** Compiled Android APKs distributed publicly can always be inspected or reverse-engineered using standard Android analysis tools. R8 obfuscation increases inspection difficulty and reduces APK size, **not** absolute protection.
- **Security Architecture Boundary:** Because client-side binaries can be unpacked, Diskey never relies on client-side secrecy—no secret backend admin keys or OAuth client secrets live in the APK, and all user data protection relies on authenticated per-user tokens and server-side Row-Level Security.
- **Play Protect & Sideloading:** Direct APK downloads distributed outside Google Play (especially via messaging apps or browsers) may trigger Android / Google Play Protect Enhanced Fraud Protection warnings due to `BIND_ACCESSIBILITY_SERVICE`. See the release notes for details and never disable Play Protect.
