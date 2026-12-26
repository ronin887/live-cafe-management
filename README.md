# live-cafe-management
Live Cafe — 3-App Multi-Tenant SaaS Gaming Cafe Management Suite (Main Web, Admin Panel &amp; Master HQ)
# Live Cafe — 3-App Multi-Tenant SaaS Gaming Cafe Management Suite

**Live Cafe** is a multi-tenant SaaS web and Android application suite built to streamline day-to-day gaming cafe operations, branch administration, and centralized multi-cafe management.

> **Note:** Live Cafe is a proprietary commercial SaaS product. Source code is kept private to protect intellectual property; a live walkthrough or demo is available upon request.

## Application Suite Overview

### 1. Main Web App (`index`)
- Customer-facing portal and live cafe operations interface.
- Smooth, responsive UI packaged for both web browsers and Android mobile access.
- Real-time data sync backed by Firebase Realtime Database.

[screenshots/main-web.png]

### 2. Admin Panel (`admin`)
- Dedicated operations dashboard for cafe owners and staff.
- Manages daily gaming sessions, customer workflows, and branch-level controls.
- Protected by role-based authentication and hardened Firebase Realtime Database security rules.

[screenshots/admin-panel.png]

### 3. Master HQ (`master`)
- Centralized super-admin control center for managing multiple gaming cafe tenants.
- Controls tenant configurations, permissions, version synchronization, and system-wide governance.
- Built for scalable multi-branch management from a single interface.

[screenshots/master-hq.png]

## Key Technical Highlights
- **Multi-Tenant Architecture:** Isolated tenant rooms with strict Firebase Realtime Database security rules (`adminUsers`, `webUsers`, and master-level validators).
- **Cross-Platform Delivery:** Unified web apps alongside 3 dedicated Android Studio WebView builds for mobile deployment.
- **Versioned Release Discipline:** Synchronized app versioning, custom branded splash flow, and hardened APK update handling.

## Tech Stack
- **Frontend:** HTML5, CSS3, JavaScript
- **Backend & Database:** Firebase Realtime Database, Custom RTDB Security Rules
- **Mobile Packaging:** Android Studio (Java, WebView)

## Author & Contact
**Uday Nishad** — BCA (Honours) | Creator of Live Cafe
- **LinkedIn:** [linkedin.com/in/uday-nishad-939113259](https://www.linkedin.com/in/uday-nishad-939113259)
- **Email:** unishad122@gmail.com
