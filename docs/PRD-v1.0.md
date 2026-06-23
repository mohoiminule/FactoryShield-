# FactoryShield — Product Requirements Document
**Version:** 1.0 — Initial Release Scope  
**Market:** Bangladesh RMG Sector  
**Compliance:** RSC · NIRAPON  
**Status:** Draft — For Development Briefing

---

## 01 — Executive Summary

FactoryShield is the only incident management platform built exclusively for the RMG sector. Where generic tools are adapted to fit garment factories, FactoryShield is engineered from the floor up — with RMG incident types, Bengali-first interfaces, RSC/NIRAPON compliance reporting, and zero-friction worker reporting built in from day one.

FactoryShield is a cloud-hosted SaaS platform, delivered via a Flutter mobile app (Android and iOS) and a responsive web dashboard. It enables factories in the Ready-Made Garment sector to report, track, escalate, and close safety and operational incidents — from needle breakage to fire sparks — in a structured, audit-ready workflow that satisfies RSC and NIRAPON compliance requirements.

The platform is designed for two distinct interaction layers: **anonymous QR-code reporting** for floor workers (no login, no app install required), and **full-featured management accounts** for supervisors, safety officers, factory GMs, and group executives.

FactoryShield launches in Bangladesh — the world's second-largest RMG exporter — with a multi-language architecture (Bengali and English at launch), configurable compliance frameworks, and a per-factory pricing model that makes it accessible to factories of all sizes via a freemium entry tier.

---

## 02 — Problem Statement

The RMG sector operates under intense pressure: buyer compliance requirements, worker safety mandates from RSC and NIRAPON, and the constant operational challenge of keeping thousands of sewing machines, workers, and production lines running without incident. Despite this, most factories in Bangladesh manage incidents the same way they did before the Rana Plaza disaster in 2013: through WhatsApp groups, paper log books, and spreadsheets.

**The core problem:** Incidents are under-reported, inconsistently recorded, and never systematically resolved. When buyers audit a factory, the paper trail either doesn't exist or cannot be exported in the required format. Corrective actions are verbal. Repeat incidents go undetected until they become crises.

Generic tools like Zoho Desk or ServiceNow exist, but they require significant configuration, are English-only, have no concept of RMG-specific incident types, and carry enterprise pricing that small and mid-size factories cannot justify. WhatsApp is free but leaves no audit trail, has no escalation, and cannot generate a compliance report.

---

## 03 — Product Vision & Positioning

**Vision:** Every incident in every RMG factory is reported, tracked, and resolved — leaving a complete, buyer-ready audit trail — without adding friction to the people on the factory floor.

**Positioning:** FactoryShield is the purpose-built incident management platform for the RMG sector — the only tool that speaks Bengali, understands needle breakage, and outputs an RSC-compliant report.

### Competitive Differentiation

| Feature | Generic Tools | WhatsApp/Excel | FactoryShield |
|---|---|---|---|
| RMG incident library | Custom setup required | None | ✓ Built-in |
| Bengali language | English only | ✓ Yes | ✓ Bengali + English |
| RSC / NIRAPON reporting | Manual export | Manual | ✓ Native format export |
| Zero-friction worker reporting | Requires account | ✓ Anyone can message | ✓ QR code, no login |
| Buyer audit CAPA workflow | Generic tickets | None | ✓ Dedicated workflow |
| Offline support | Requires internet | Requires internet | ✓ Offline-first |
| Pricing model | Per-seat (expensive) | Free | ✓ Per-factory, freemium |
| Onboarding time | Weeks | Instant | ✓ 1 day |

---

## 04 — Target Market

FactoryShield targets the Ready-Made Garment (RMG) sector in Bangladesh, with planned expansion to India, Sri Lanka, Vietnam, and Cambodia in later phases.

| Segment | Description | Entry Plan |
|---|---|---|
| Small factories | Under 500 workers. Family-owned. Manual processes. Limited compliance staff. | Freemium |
| Mid-size factories | 500–2,000 workers. Dedicated compliance officer. Active RSC or NIRAPON relationship. | Starter / Growth |
| Factory groups | 2,000+ workers across 3–10 factories. Corporate governance. Major buyers (H&M, Zara, Gap). | Enterprise |

**Primary launch market:** Bangladesh — approximately 4,500 export-oriented RMG factories employing over 4 million workers.

---

## 05 — User Roles & Permissions

FactoryShield serves two interaction models: **anonymous floor reporting** (no account required) and **role-based management accounts**.

| Role | Access Method | Scope | 2FA | Default Notifications |
|---|---|---|---|---|
| Worker (Reporter) | QR code → web form. No account. | Submit incident only | N/A | None |
| Floor Supervisor | Flutter mobile app | Zone-level: acknowledge, update, add notes | Optional | Push — all incidents in assigned zones |
| Production Manager | Flutter app + web | Floor-level: all incidents, assign supervisors, view SLA | Optional | Push all; SMS — Critical only |
| Safety Officer | Flutter app + web dashboard | Factory-level: all incidents, CAPA, compliance reports | **Mandatory** | Push + SMS Critical & High; Email daily digest |
| Factory GM | Flutter app + web dashboard | Full factory visibility, approve CAPA closures, configure escalation | **Mandatory** | SMS Critical; Email weekly summary |
| Compliance Officer | Web dashboard | Read-only + export: all incidents, CAPAs, RSC/NIRAPON reports | **Mandatory** | Email — CAPA due reminders, audit findings |
| Group Admin | Web dashboard | Cross-factory visibility, user management, subscription, API keys | **Mandatory** | Email — monthly cross-factory summary |

> All notification defaults are auto-assigned at account creation based on role. Every channel (push, SMS, email) is configurable per user by the Factory GM or Group Admin.

---

## 06 — Feature Requirements

### 6.1 Anonymous QR-Based Incident Reporting

Each factory zone has a physical QR code posted at a visible location. Scanning it opens a Progressive Web App form in the device browser — no app install, no login.

- Each QR code is factory- and zone-specific; scanning it pre-fills the location field automatically.
- The form displays in Bengali by default, with a language toggle (English). Additional languages can be enabled per factory.
- Reporter selects incident type from a pre-defined RMG category list (dropdown with icons for low-literacy users).
- Optional: photo, video, or document attachment (any file type, compressed on-device before upload).
- Optional: free-text description field (maximum 500 characters).
- On submission, the reporter receives a confirmation in Bengali with an incident reference number.
- The form works offline: submissions are queued in browser local storage and auto-submitted when connectivity returns, with original submission timestamp preserved.
- No personal data is required or collected. IP address is not stored.
- QR codes are generated in the management dashboard and can be printed as A4/A5 posters with zone name, factory name, and Bengali instructions.

---

### 6.2 Incident Categories & Severity

Severity is **system-assigned** based on incident type — reporters do not manually choose a severity level. This prevents under-reporting of critical incidents.

| Severity | Response SLA | Example Incident Types | CAPA Required |
|---|---|---|---|
| 🔴 Critical | 5 minutes | Fire spark, chemical spill, worker injury, structural hazard, electrical fault | Mandatory |
| 🟡 High | 30 minutes | Machine unserviceable, power failure, water leakage, blocked exit | Mandatory |
| 🟢 Low | 4 hours | Needle breakage, minor equipment fault, tool missing, noise complaint | Optional |
| 🔵 Buyer Audit | Configurable (by buyer deadline) | Audit findings from H&M, Zara, Gap, M&S, PVH and other buyers | Always required |

- Factory admins can add custom incident types to Low and High categories.
- Critical category types are platform-defined and cannot be removed.

---

### 6.3 Incident Workflow & Escalation

**Status lifecycle:**

```
Reported → Acknowledged → In Progress → CAPA (if required) → Verified → Closed
```

Each status transition is timestamped and logged to a non-editable audit trail. The first user to acknowledge becomes the incident **owner**.

**Escalation chain (configurable per factory):**

| Level | Role | Trigger |
|---|---|---|
| 1 | Floor Supervisor (assigned zone) | Immediately on report |
| 2 | Production Manager | If Supervisor does not acknowledge within X minutes |
| 3 | Safety Officer / Factory GM | If Production Manager does not respond within Y minutes |

**Defaults:** Critical: 5 min / 10 min · High: 15 min / 30 min · Low: 2 hr / 6 hr

- An incident cannot be closed without a resolution note (minimum 20 characters).
- Re-opening a closed incident is allowed by Safety Officer and above, creating a new audit trail entry.
- Duplicate detection: same zone + same incident type within 30 minutes prompts confirmation.

---

### 6.4 CAPA Management (Corrective & Preventive Action)

CAPA is mandatory for Critical and High severity incidents and all Buyer Audit Findings. Optional for Low severity.

| CAPA Field | Required | Format |
|---|---|---|
| Root cause | Yes | Dropdown + free text |
| Immediate corrective action taken | Yes | Free text + attachments |
| Preventive measure | Yes | Free text |
| Responsible person | Yes | Assigned from user list |
| Target completion date | Yes | Date picker; reminders at 7d, 3d, 1d before |
| Verification evidence | Yes (before close) | Free text + attachments |
| Verified by | Yes | Safety Officer or GM role required |

- Buyer Audit Finding CAPAs are exportable as a formatted PDF report for direct submission to buyers.
- Overdue CAPAs appear in a dedicated dashboard widget visible to Safety Officers and above.
- CAPA completion rate is tracked as a KPI in the Compliance reporting tier.

---

### 6.5 Notification System

All three channels are available from launch. Each is independently configurable per user, per severity, by the Factory GM or Group Admin.

| Channel | Default Recipients | Trigger Events |
|---|---|---|
| Push Notification | Floor Supervisor, Production Manager, Safety Officer | New incident, escalation, status change, CAPA assigned, CAPA overdue |
| SMS | Safety Officer (Critical), Factory GM (Critical), Group Admin (Critical) | New Critical incident, unacknowledged escalation, critical CAPA overdue |
| Email | Compliance Officer, Factory GM, Group Admin | Daily digest, CAPA due reminders, weekly compliance summary, scheduled reports |

- Notification preferences are managed per user in Profile Settings, overridable by Factory GM.
- Notification history (last 90 days) visible in the user's notification centre.
- "Do not disturb" hours configurable per user. Critical SMS is exempt from DND settings.

---

### 6.6 Compliance Framework — RSC & NIRAPON

Each factory configures its active compliance framework: RSC, NIRAPON, or both.

- Factory-level toggle: RSC, NIRAPON, or both. Configurable by Factory GM and Group Admin.
- RSC-format incident reports: exportable as PDF and Excel in the RSC-required template structure.
- NIRAPON-format incident reports: exportable as PDF and Excel in the NIRAPON-required template structure.
- Buyer Audit Finding records include: buyer name, audit date, finding description, severity, CAPA plan, and closure evidence.
- All compliance reports filterable by date range, incident type, severity, factory, and zone.
- Compliance reports include a digital signature field (typed name + timestamp) for the Safety Officer signatory.
- Report templates are maintained by the FactoryShield platform team and updated when RSC or NIRAPON update their formats.

---

### 6.7 Reporting & Analytics

Three reporting tiers correspond to three organisational levels. All reports are accessible from the web dashboard. Scheduled delivery is available for all tiers.

| Tier | Audience | Frequency | Key Reports |
|---|---|---|---|
| Operational | Floor Supervisor, Production Manager | Daily / real-time | Open incidents by zone/line; overdue CAPAs; SLA performance; incidents by shift |
| Compliance | Safety Officer, Compliance Officer, GM | Weekly / monthly | Incident frequency by type/severity; CAPA completion rate; repeat incident trend; RSC/NIRAPON export; Buyer Audit Findings status |
| Executive | Factory GM, Group Admin, Owner | Monthly | Cross-factory comparison; trend lines; CAPA overdue heat map; board-level safety summary PDF; safety score per factory |

- All reports filterable by: date range, factory, zone, production line, incident type, severity, and reporter role.
- Reports exportable as PDF and Excel on all paid plans.
- Scheduled report delivery: any report emailed automatically on a custom schedule.

---

### 6.8 Attachment Management

- All incident types support attachments from day one: photos, videos, PDFs, and documents (DOC, DOCX, XLS, XLSX).
- Maximum file size per attachment: 50 MB. Maximum attachments per incident: 10.
- Images compressed on-device before upload where possible. Video and documents uploaded as-is.
- Stored on FactoryShield's own infrastructure with encryption at rest.
- In offline mode, attachments stored locally and synced when connectivity is restored. Incident shows "media pending" flag until sync completes.
- Buyer Audit Finding CAPAs: all supporting evidence included in the PDF export package.
- Attachment downloads require authentication — no public URLs.
- Retention: 5 years for standard incidents, 7 years for CAPA records.

---

### 6.9 Offline Mode

Offline-first is a core design principle, not a feature flag.

- The Flutter mobile app stores incident data in a local SQLite database (via Drift/Floor). All read/write operations target local storage first.
- A background sync queue processes pending operations when connectivity is detected. Sync order: oldest first.
- Offline-created incidents retain the **local device timestamp** as the authoritative report time, not the sync time — critical for compliance audit trail integrity.
- Incidents created offline are flagged with "Synced from offline" in the audit trail.
- Conflict resolution: if the same incident was modified by two users offline, the later sync is applied and both versions logged.
- The app's connectivity status is clearly displayed in the UI at all times.
- Offline storage target: 90 days of incident data locally before older records are pruned (cloud copy remains).
- The QR web form implements a service worker to cache the form offline; unsubmitted forms queued in IndexedDB and retried automatically.

---

### 6.10 Multi-tenancy & Organisational Structure

**Tenancy hierarchy:** Group → Factory → Zone → Production Line

- A **Group** tenant can contain 1–unlimited factories under one subscription and billing entity.
- Factory-level users cannot see data from other factories in the group unless granted cross-factory read access by the Group Admin.
- Group Admins see aggregate dashboards across all factories with drill-down into individual factories.
- Each factory configures its own: zone structure, production lines, escalation thresholds, compliance framework, notification defaults, and incident type library.
- Group-level settings override individual factory settings only where explicitly set (e.g., mandatory 2FA for all group factories).
- Billing is managed at Group or Factory level. Group billing receives bundle discount for multiple factories.
- Data isolation: no cross-tenant data access. Tenant data segregated by tenant ID in all database queries.

---

### 6.11 Authentication & Security

| Role | Login Method | 2FA |
|---|---|---|
| Worker (QR reporter) | No login | N/A |
| Floor Supervisor | Email + password | Optional |
| Production Manager | Email + password | Optional |
| Safety Officer | Email + password / Google SSO | **Mandatory** |
| Factory GM | Email + password / Google SSO | **Mandatory** |
| Compliance Officer | Email + password / Google SSO | **Mandatory** |
| Group Admin | Email + password / Google SSO | **Mandatory** |

- Google SSO available on Growth and Enterprise plans.
- 2FA via TOTP (Google Authenticator, Authy). SMS OTP as fallback.
- Password policy: minimum 10 characters, at least one number and one symbol. Bcrypt hashing.
- Session timeout: default 8 hours (one factory shift). Configurable per factory (min 1 hour, max 24 hours).
- Failed login lockout: 5 failed attempts → 15-minute lockout. Factory GM notified.
- Password reset via email OTP (6-digit code, 10-minute expiry).
- All API endpoints use JWT bearer tokens (24-hour expiry).
- QR form rate-limited: maximum 20 submissions per 10 minutes per QR code.
- All data in transit: TLS 1.3. All stored data: AES-256 encryption at rest.
- User activity logs retained for 2 years.
- ISO 27001 certification: planned post-launch.

---

### 6.12 Open API

- RESTful API available from day one on all paid plans (Starter and above).
- API versioned from launch: `/v1/`. Prior versions supported for minimum 12 months after new version release.
- Authentication: API key (factory-scoped) for server-to-server; OAuth 2.0 client credentials for programmatic access.
- Core endpoints: incidents (CRUD), CAPA records (read + update status), users (read), factories/zones (read), reports (generate and export).
- Webhook support: register a URL to receive POST events for incident created, status changed, CAPA due, escalation triggered. Signed with HMAC-SHA256.
- Rate limiting: 1,000 requests/hour per API key. Enterprise: 10,000 requests/hour.
- CSV and Excel export via API and web dashboard on all paid plans.

---

## 07 — Non-Functional Requirements

| Requirement | Target |
|---|---|
| Uptime SLA | 99.5% monthly (excludes planned maintenance, 48-hour advance notice) |
| API response time | P95 < 400ms reads; P95 < 800ms writes |
| QR form load time | < 2 seconds on 3G connection (Bangladesh average) |
| Mobile app cold start | < 3 seconds on mid-range Android (2GB RAM) |
| Push notification delivery | < 5 seconds from incident creation (P90) |
| SMS delivery | < 30 seconds from trigger (P90, via gateway SLA) |
| Data retention — incidents | 5 years |
| Data retention — CAPA records | 7 years |
| Data retention — user activity logs | 2 years |
| Deleted factory data grace period | 90 days before permanent deletion |
| Backup frequency | Daily automated. 30-day backup retention. Point-in-time recovery. |
| Scalability | Horizontal scaling to 10,000 concurrent active factories without re-architecture |
| Localisation | Multi-language architecture. Bengali + English at launch. New languages via translation file (no code change). |
| Accessibility | Web dashboard: WCAG 2.1 AA. QR form: iconographic selection for low-literacy users. |
| Browser support | Chrome 90+, Firefox 88+, Edge 90+, Safari 14+. QR form: any browser from 2019+. |

---

## 08 — Pricing & Business Model

FactoryShield uses a **per-factory subscription model** — not per-seat. Annual billing with 2 months free is the default offering.

| Plan | Price | Factory Size | Key Features |
|---|---|---|---|
| **Free** | $0/month | Up to 100 workers | 1 factory, 3 zones, 1 admin, QR reporting, Low severity only, push notifications, 30-day dashboard history |
| **Starter** | $99/month | Under 500 workers | 1 factory, unlimited zones, 5 admin users, all severity levels, push/SMS/email, CAPA, basic RSC/NIRAPON export, 1-year history |
| **Growth** | $249/month | 500–2,000 workers | 1 factory, 15 admin users, full RSC + NIRAPON reports, Buyer Audit Findings, Google SSO, open API, scheduled reports, 5-year history |
| **Enterprise** | $499+/month | 2,000+ workers / Groups | Unlimited factories, unlimited users, cross-factory dashboard, custom compliance templates, webhooks, dedicated onboarding, 7-year history |

**Add-ons:**
- SMS alerts: charged at cost + 20% margin, passed through to factory subscription.
- Group bundle: discount pricing for multiple factories under Enterprise.
- Dedicated onboarding + training: one-time fee.

**Annual billing:** 2 months free (16.7% discount). 30-day free trial for all tiers.

---

## 09 — Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| Mobile App | Flutter (Dart) | Single codebase for Android + iOS. Strong offline support via Drift/SQLite. Performance on mid-range Android. |
| Web Dashboard | React + TypeScript | Component-based, accessible, SSR-capable for fast load on slower connections. |
| QR Web Form | PWA (lightweight JS) | No app install. Service Worker for offline. Optimised for 3G load speed. |
| Backend API | Node.js + TypeScript (or Laravel PHP) | REST API. JWT authentication. Webhook dispatcher. Background job queue. |
| Database | PostgreSQL | Multi-tenant with row-level security. JSONB for flexible incident metadata. Full-text search. |
| File Storage | Own infrastructure (S3-compatible) | FactoryShield-owned servers. AES-256 at rest. CDN layer for media delivery. |
| SMS Gateway | Twilio + local Bangladesh gateway | Dual gateway: Twilio for reliability + local BD gateway for lower latency and cost. |
| Push Notifications | FCM (Firebase Cloud Messaging) | Reliable Android delivery. APNs for iOS. |
| Hosting | Own infrastructure (self-hosted) | Full data sovereignty. ISO 27001 certification path. |
| CI/CD | GitLab CI / GitHub Actions | Automated test and deployment pipeline. Staging mirrors production. |

---

## 10 — Phased Roadmap

### Phase 1 — MVP (Months 1–4)
- Anonymous QR web form (Bengali/English)
- All severity levels + Buyer Audit category
- 3-tier escalation workflow
- Flutter app — Android + iOS
- Offline-first sync engine (Drift/SQLite)
- Push + SMS + email notifications
- Basic operational dashboard
- All attachment types supported
- Google SSO
- Mandatory 2FA for senior roles
- Factory + Group tenancy
- Freemium + Starter plan billing

### Phase 2 — Growth (Months 5–8)
- CAPA management module
- RSC export (PDF + Excel)
- NIRAPON export (PDF + Excel)
- RSC / NIRAPON toggle per factory
- Buyer Audit Finding CAPA PDF export
- Compliance reporting tier
- Scheduled report delivery
- Open REST API (v1) + webhook support
- Growth plan billing + annual discount
- Notification preference centre
- Repeat incident detection

### Phase 3 — Enterprise (Months 9–12)
- Group cross-factory dashboard
- Executive reporting tier + safety score per factory
- Cross-factory CAPA heat map
- Custom compliance templates
- Third language support (multi-language)
- Enterprise plan billing + group discount
- Dedicated onboarding workflow
- API v2 with OAuth 2.0
- In-app audit trail export
- ISO 27001 pre-audit readiness

---

## 11 — Success Metrics

| Metric | Target |
|---|---|
| Factories onboarded | 50 within 6 months of MVP launch |
| Incident acknowledgement rate within SLA | 80% at month 3 |
| Factory onboarding time | Under 1 day from sign-up to first live incident |
| CAPA on-time completion rate | 70% across active factories at month 6 |
| Freemium to paid conversion | 15% within 90 days |
| Monthly churn rate (paid plans) | Under 5% |

**Secondary metrics:** QR form submission rate per factory per day · Average time from report to acknowledgement · Percentage of incidents with photo evidence attached

---

## 12 — Risks & Assumptions

| Risk / Assumption | Likelihood | Mitigation |
|---|---|---|
| Factory WiFi unreliable on the floor | High — by design | Offline-first architecture. QR form uses service worker. All critical paths work without connectivity. |
| Low digital literacy among floor workers | High | QR form: no login, no install. Iconographic incident selection. Bengali default. Maximum 3 steps to submit. |
| RSC or NIRAPON change report formats | Medium | Report templates maintained platform-side. Updated without app releases. Monitoring RSC/NIRAPON announcements. |
| SMS delivery failure in Bangladesh | Medium | Dual gateway: Twilio + local BD gateway. Fallback to push if SMS fails. Delivery status tracked per message. |
| Incident under-reporting culture | High | Anonymous QR reporting removes identity fear. Dashboards reward reporting rate, not incident count. |
| Buyer data residency requirements | Medium | Own infrastructure gives flexibility. Data residency statement in Enterprise contracts. |
| Competing free or buyer-provided platforms | Medium | Differentiation: RMG-specific depth + Bengali-first UX + RSC/NIRAPON native format. Freemium removes cost objection. |

---

## 13 — Glossary

| Term | Definition |
|---|---|
| **RMG** | Ready-Made Garment. The export-oriented garment manufacturing industry, particularly in Bangladesh. |
| **RSC** | Readiness, Sustainability and Compliance — the industry initiative (formerly Accord) overseeing factory safety in Bangladesh. |
| **NIRAPON** | Worker safety programme (formerly Alliance for Bangladesh Worker Safety), operating parallel to RSC. |
| **CAPA** | Corrective and Preventive Action. Formal documented response to an incident covering root cause, action taken, and recurrence prevention. |
| **QR Reporter** | Any person who reports an incident via QR code web form, without a named account. |
| **SLA** | Service Level Agreement. Maximum time from incident report to first acknowledgement per severity level. |
| **Escalation** | Automatic notification of a higher-authority role when an incident is not acknowledged within the SLA window. |
| **Group** | A FactoryShield tenant that owns multiple factories under one account and billing relationship. |
| **Zone** | A defined area within a factory (e.g., Floor 3 — Sewing Line A). QR codes are zone-specific. |
| **BGMEA** | Bangladesh Garment Manufacturers and Exporters Association — the primary industry body for RMG factories in Bangladesh. |
| **Buyer Audit Finding** | A compliance finding raised by an international buyer during a factory audit. Managed as a separate category with mandatory CAPA and deadline tracking. |
| **Offline-first** | Design principle where the application functions fully without network connectivity, syncing to the server when a connection is available. |

---

*FactoryShield PRD v1.0 — Confidential — For Development Briefing*
