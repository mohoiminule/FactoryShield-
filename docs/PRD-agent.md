# FactoryShield — Product Requirements Document

**Label:** `ready-for-agent`  
**Market:** Bangladesh RMG Sector  
**Compliance:** RSC · NIRAPON  
**Phase:** MVP (Phase 1)

---

## Problem Statement

Factories in Bangladesh's Ready-Made Garment (RMG) sector manage safety incidents through WhatsApp groups, paper log books, and spreadsheets. Incidents are under-reported — workers fear identification — inconsistently recorded, and never systematically resolved. When buyers or RSC/NIRAPON auditors review a factory, the paper trail either doesn't exist or cannot be exported in the required format. Corrective actions are verbal and untracked. Repeat incidents go undetected until they become crises.

Generic incident tools (Zoho Desk, ServiceNow) are English-only, unaware of RMG incident types (needle breakage, chemical spill, blocked exit), require weeks of setup, and carry per-seat pricing that most Bangladeshi factories cannot justify. The result is a sector-wide compliance gap that exposes factories to buyer sanctions, RSC/NIRAPON findings, and preventable worker harm.

---

## Solution

FactoryShield is a cloud-hosted SaaS platform — delivered via a Flutter mobile app (Android + iOS) and a responsive web dashboard — that enables RMG factories to report, track, escalate, and close safety and operational incidents in a structured, audit-ready workflow that satisfies RSC and NIRAPON compliance requirements.

Two interaction models coexist. Floor workers scan a zone-specific QR code, open a Bengali-first Progressive Web App form in their browser (no login, no install), and submit in under 60 seconds. Supervisors, safety officers, and management use full-featured role-based accounts on mobile and web to manage the incident lifecycle: acknowledge, assign, progress, CAPA, verify, close — with every transition timestamped in a non-editable audit trail.

Severity is system-assigned from the incident type, so reporters cannot inadvertently under-categorise a critical event. An escalation engine automatically notifies higher-authority roles when SLA windows are missed. RSC and NIRAPON compliance reports are generated natively in the required format and exported as PDF or Excel.

---

## User Stories

### Worker (QR Reporter)

1. As a worker, I want to scan a QR code posted in my factory zone to open a reporting form, so that I can report an incident without downloading an app or creating an account.
2. As a worker, I want the form to display in Bengali by default, so that I can understand and complete it accurately regardless of my English literacy.
3. As a worker, I want to select my incident type from a list with icons, so that I can identify the correct category even if I struggle with written text.
4. As a worker, I want to submit an incident report entirely anonymously, so that I am not afraid of management retaliation for reporting a hazard.
5. As a worker, I want to receive an on-screen confirmation with a reference number after submitting, so that I know the report reached the system successfully.
6. As a worker, I want to submit a report when my phone has no internet connection, so that factory WiFi problems do not prevent me from reporting a safety hazard.
7. As a worker, I want to attach a photo to my report, so that I can provide visual evidence of the problem I observed.
8. As a worker, I want the QR form to load in under 2 seconds on a mobile connection, so that the reporting process feels fast and does not discourage use.
9. As a worker, I want to switch the form language to English at any time, so that multilingual workers can choose the language they are most comfortable in.
10. As a worker, I want to add a brief free-text description to my report, so that I can include context that the incident type category does not capture.

### Floor Supervisor

11. As a floor supervisor, I want to receive a push notification immediately when an incident is reported in my assigned zone, so that I can respond without checking the app manually.
12. As a floor supervisor, I want to acknowledge an incident from the mobile app to become its owner, so that the system and my team know who is handling it.
13. As a floor supervisor, I want to add progress notes and attachments to an incident I own, so that my resolution steps are documented in the audit trail.
14. As a floor supervisor, I want to see a list of all open incidents in my assigned zones, so that I can prioritise my response across the shift.
15. As a floor supervisor, I want to update an incident's status to "In Progress" when I begin resolving it, so that the management dashboard reflects the current situation accurately.
16. As a floor supervisor, I want to work with the app when the factory WiFi is down, so that connectivity problems do not interrupt incident tracking.
17. As a floor supervisor, I want to see the severity level and SLA countdown for each incident I own, so that I know which ones are most urgent.
18. As a floor supervisor, I want to close a Low severity incident with a resolution note, so that completed incidents are removed from my open queue.

### Production Manager

19. As a production manager, I want to see all open incidents across every production line on my floor, so that I have a full operational picture at any moment.
20. As a production manager, I want to receive an escalation push notification when a supervisor in my floor has not acknowledged an incident within the SLA window, so that I can intervene before the situation worsens.
21. As a production manager, I want to receive a Critical incident SMS alert, so that emergencies reach me even when I am not actively using the app.
22. As a production manager, I want to reassign an incident to a different supervisor, so that I can respond to a supervisor being unavailable or overloaded.
23. As a production manager, I want to view real-time SLA performance by zone and production line, so that I can identify where incident response is consistently slow.
24. As a production manager, I want to view a daily operational report summarising open incidents, overdue CAPAs, and SLA performance per shift, so that I start each shift with a clear picture.
25. As a production manager, I want to add my own notes to any incident on my floor, so that I can record management-level context without overwriting the supervisor's entries.

### Safety Officer

26. As a safety officer, I want to initiate a CAPA record for any Critical or High severity incident, so that corrective and preventive actions are formally documented.
27. As a safety officer, I want to assign a CAPA to a responsible person with a target completion date, so that accountability is clear and trackable.
28. As a safety officer, I want to receive automated reminders at 7, 3, and 1 day before a CAPA deadline, so that overdue CAPAs do not slip through without intervention.
29. As a safety officer, I want to verify CAPA completion and record verification evidence, so that the closure step requires substantive proof, not just a status change.
30. As a safety officer, I want to see an overdue CAPA dashboard widget, so that I can chase responsible parties efficiently without running a manual report.
31. As a safety officer, I want to re-open a Closed incident, so that I can document a recurrence or correct a premature closure.
32. As a safety officer, I want to view the complete status lifecycle and non-editable audit trail for any incident, so that I can reconstruct the full history during an RSC or NIRAPON inspection.
33. As a safety officer, I want to export an RSC-format incident report as PDF and Excel, so that I can submit directly to RSC without manual reformatting.
34. As a safety officer, I want to export a NIRAPON-format incident report as PDF and Excel, so that I comply with both frameworks from the same data set.
35. As a safety officer, I want to filter all incident reports by date range, factory, zone, incident type, and severity, so that I can generate targeted reports for specific audit requests.
36. As a safety officer, I want to detect and view repeat incidents by type and zone, so that I can identify recurring hazards that require structural corrective action.
37. As a safety officer, I want a weekly compliance summary automatically emailed to me, so that I always have current metrics without generating them manually.
38. As a safety officer, I want 2FA enforced on my account, so that my access to sensitive compliance data is protected.
39. As a safety officer, I want to configure my notification preferences by severity and channel, so that I receive alerts on what matters without being overwhelmed.
40. As a safety officer, I want to add a digital signature to a compliance report before exporting, so that signatory accountability is embedded in the exported document.

### Factory GM

41. As a factory GM, I want to approve CAPA closures before an incident is marked fully resolved, so that I maintain oversight of all critical corrective actions.
42. As a factory GM, I want to configure the escalation thresholds (SLA windows) per severity level, so that the escalation chain matches my factory's operational reality.
43. As a factory GM, I want to configure notification defaults for each role, so that new users start with sensible alert settings that fit our shift patterns.
44. As a factory GM, I want to add custom incident types to the Low and High severity categories, so that factory-specific hazards not in the default library are covered.
45. As a factory GM, I want to toggle RSC, NIRAPON, or both as active compliance frameworks for my factory, so that only the relevant workflows and reports appear in the interface.
46. As a factory GM, I want to receive an SMS alert when a Critical incident is not acknowledged within 5 minutes, so that critical emergencies escalate to my level when the chain below fails to respond.
47. As a factory GM, I want to generate and print a QR code poster for each zone in my factory from the management dashboard, so that physical reporting stations can be set up without technical assistance.
48. As a factory GM, I want to view a monthly executive report showing incident trends, CAPA completion rate, and SLA performance, so that I can present a safety summary to ownership and buyers.
49. As a factory GM, I want to create and manage all factory user accounts, assign roles, and override individual notification settings, so that I have full administrative control of my factory instance.
50. As a factory GM, I want to configure "do not disturb" hours that suppress non-critical alerts, so that low-priority notifications do not disturb shift change or prayer times.

### Compliance Officer

51. As a compliance officer, I want read-only access to all incident and CAPA records for my factory, so that I can audit without any risk of modifying live records.
52. As a compliance officer, I want to filter incident records by date range, incident type, severity, zone, and reporter role, so that I can prepare targeted reports for specific buyer audit requests.
53. As a compliance officer, I want to export a Buyer Audit Finding CAPA report as a formatted PDF, so that I can submit it directly to the buyer without reformatting.
54. As a compliance officer, I want to see all open Buyer Audit Findings and their CAPA status in a single view, so that no finding is overlooked before the next buyer visit.
55. As a compliance officer, I want to schedule compliance reports to be emailed to me automatically on a fixed cadence, so that I always have current documentation without manual intervention.
56. As a compliance officer, I want CAPA due date reminders, so that I can proactively follow up with responsible parties before deadlines pass.
57. As a compliance officer, I want the compliance report exports to include a digital signature field for the Safety Officer, so that the export is immediately suitable for official submission.

### Group Admin

58. As a group admin, I want to view an aggregate incident dashboard across all factories in our group, so that I can identify which factories are lagging on safety performance.
59. As a group admin, I want to drill down from the group view into any individual factory, so that I can investigate a metric anomaly without requiring that factory's admin credentials.
60. As a group admin, I want to manage users and roles across all factories from one interface, so that onboarding a new safety officer at any factory does not require separate logins.
61. As a group admin, I want to enforce mandatory 2FA for all users across all factories in our group, so that our security policy is applied consistently.
62. As a group admin, I want to manage billing and subscriptions for all factories under our group account, so that invoicing is consolidated rather than arriving separately from each factory.
63. As a group admin, I want to receive a monthly cross-factory safety summary by email, so that I can report to the board without manually assembling data from each factory.
64. As a group admin, I want to generate and manage REST API keys for each factory, so that our ERP or HR system can integrate with FactoryShield programmatically.
65. As a group admin, I want to view a CAPA overdue heat map across all factories, so that I can prioritise compliance support to the highest-risk locations.

### Developer / API Integrator

66. As an API integrator, I want to access incident and CAPA records via a versioned REST API, so that our ERP system can consume FactoryShield data without manual exports.
67. As an API integrator, I want to register a webhook URL for incident lifecycle events, so that my downstream system is notified in real time without polling.
68. As an API integrator, I want webhook payloads signed with HMAC-SHA256, so that I can verify authenticity before processing.
69. As an API integrator, I want to authenticate server-to-server via API key, so that integration does not depend on a named user account.
70. As an API integrator, I want the API rate limit to be clearly documented and enforced with sensible error responses, so that I can build retry logic without guesswork.

---

## Implementation Decisions

### Tenancy Hierarchy

A four-level hierarchy models the organisational structure: **Group → Factory → Zone → Production Line**. A Group is the top-level billing and governance entity; it may own one or many factories. Tenant isolation is enforced by a `tenant_id` column in all database tables with row-level security in PostgreSQL — not by separate schemas or databases. Factory-level users cannot see data from sibling factories unless the Group Admin grants cross-factory read access.

### Incident State Machine

Every incident follows a linear lifecycle with one exception path:

```
Reported → Acknowledged → In Progress → [CAPA Required?] → Verified → Closed
                                              └─ CAPA → Verified → Closed
```

Every state transition is timestamped and appended to a non-editable audit trail. The first user to acknowledge becomes the incident **owner**. Closing requires a resolution note of at least 20 characters. Re-opening a Closed incident is permitted for Safety Officer and above and creates a new audit trail entry.

### Severity Assignment

Severity is system-assigned from the incident type at the moment of submission — the reporter has no severity input. Critical incident types are platform-defined and cannot be removed by factory admins. Factory admins may add custom types to the Low and High categories only.

### Escalation Engine

The escalation engine is a background job that inspects open, unacknowledged incidents and compares their `reported_at` timestamp to the configured SLA window for their severity. When a window is missed, it dispatches notifications to the next role in the escalation chain and logs the escalation event. The engine receives a **clock interface** rather than calling the system clock directly, so integration tests can advance time without sleeping.

Escalation chain defaults:

| Severity | Level 1 trigger | Level 2 trigger |
|---|---|---|
| Critical | 5 min | 10 min |
| High | 15 min | 30 min |
| Low | 2 hr | 6 hr |

Each factory configures its own thresholds. Defaults apply until overridden.

### CAPA as Sub-Entity

A CAPA record is a child entity of an incident, not a standalone record. The `incident_id` foreign key is mandatory. An incident's status cannot advance to Verified without a CAPA if one is required for its severity. CAPA records have their own lifecycle: `Draft → Submitted → In Progress → Pending Verification → Closed`. CAPA closure requires a Safety Officer or GM to submit verification evidence.

### Audit Trail

All status transitions, CAPA updates, user comments, and notification dispatches are appended to an append-only `incident_events` table. Rows are never updated or deleted. The audit trail is exposed via the API and visible in the incident detail view.

### Offline-First Architecture

The Flutter mobile app stores all incident data in a local SQLite database via Drift. All reads and writes target local storage first; a background sync queue processes pending operations when connectivity is restored, oldest-first. The authoritative report timestamp is the **local device time at submission**, not the sync time. Offline-created incidents are flagged as `synced_from_offline` in the audit trail.

The QR PWA uses a service worker to cache the form offline and an IndexedDB queue to hold unsubmitted reports. Queued submissions are retried automatically when connectivity returns.

### Notification Dispatch

Three channels: push (FCM/APNs), SMS (Twilio + local Bangladesh gateway dual-routing), email. Each channel is independently configurable per user, per severity, by the Factory GM or Group Admin. A notification preference entity stores the user's per-channel, per-severity opt-in state. "Do not disturb" hours suppress non-Critical notifications; Critical SMS is exempt from DND. The notification dispatcher is abstracted behind a channel interface so test doubles can replace real gateway calls.

### Compliance Report Templates

RSC and NIRAPON report templates are maintained as platform-owned assets by the FactoryShield team, not embedded in application code. When RSC or NIRAPON update their required formats, the template is updated without an application release. Reports are generated server-side as PDF and Excel.

### Authentication & Security

- Passwords: bcrypt hashing, minimum 10 characters.
- API: JWT bearer tokens, 24-hour expiry.
- 2FA: TOTP (authenticator app), mandatory for Safety Officer, Factory GM, Compliance Officer, Group Admin. SMS OTP as 2FA fallback.
- Google SSO: available on Growth and Enterprise plans.
- Session timeout: 8-hour default (one shift), configurable 1–24 hours per factory.
- QR form: rate-limited to 20 submissions per 10 minutes per QR code. No personal data collected or stored.
- All data in transit: TLS 1.3. All stored data: AES-256 at rest.

### API Design

RESTful, versioned under `/v1/` from launch. Prior versions supported for a minimum of 12 months after a new version is released. Factory-scoped API keys for server-to-server access. Webhooks signed with HMAC-SHA256. Core resources: incidents, capa-records, users, factories, zones, reports.

---

## Testing Decisions

### What makes a good test

Tests must verify **external behaviour** — what the system does as observed from the API boundary — not internal implementation details. A test should pass or fail based on the contract (HTTP status codes, response shapes, state transitions), not on which function was called internally. Tests that assert on private state, mock internal modules, or inspect database rows directly are fragile and should be avoided.

### Primary seam: REST API

All behavioural tests are written as HTTP-level integration tests that call the API against a real PostgreSQL test database. This single seam covers:

- Incident submission (QR reporter path and authenticated path)
- State machine transitions (acknowledge, progress, CAPA initiation, verification, closure)
- Escalation triggering (clock interface is injected; tests advance time programmatically)
- CAPA lifecycle (create, assign, submit evidence, close)
- Compliance report generation (fixture incidents → assert output shape matches RSC/NIRAPON format)
- Notification dispatch (fake channel adapters record dispatched messages; tests assert on the recorded log)
- Tenant isolation (requests with one factory's credentials must not see another factory's data)
- Authentication and authorisation (role-based access control on all endpoints)

### Secondary seam: escalation engine clock

The escalation engine accepts a clock interface. Tests inject a deterministic clock and advance it to trigger escalation windows without sleeping. This is the only seam below the API level.

### Prior art

No existing tests exist — this is a greenfield codebase. The convention established here (HTTP-level integration tests + real DB + fake notification adapters) should be the template for all future test additions.

---

## Out of Scope

- **Phase 2 features:** Full CAPA management module, RSC export, NIRAPON export, Buyer Audit Finding CAPA PDF, compliance reporting tier, scheduled report delivery, open REST API, webhook support, repeat incident detection. These are slated for Months 5–8.
- **Phase 3 features:** Cross-factory group dashboard, executive reporting tier, CAPA heat map, custom compliance templates, third language support, Enterprise plan, ISO 27001 readiness. Slated for Months 9–12.
- **iOS-specific optimisations** beyond Android/iOS parity in Flutter.
- **Custom report builder** — reports follow platform-defined templates only.
- **AI/ML incident prediction** or intelligent categorisation.
- **Integration marketplace** — only the REST API and webhooks are in scope.
- **Expansion beyond Bangladesh** — India, Sri Lanka, Vietnam, Cambodia are planned future markets, not MVP scope.
- **ISO 27001 certification** — planned post-launch.
- **Multi-language beyond Bengali/English** — architecture supports additional languages via translation file, but no third language ships at MVP.

---

## Further Notes

- **Duplicate detection:** same zone + same incident type within 30 minutes prompts the submitter for confirmation before creating a second incident record. This is UX guidance only — the system does not silently merge or discard.
- **QR poster generation:** the management dashboard generates printable A4/A5 poster assets with zone name, factory name, Bengali instructions, and the QR code embedded. Requires no external design tool.
- **Attachment retention:** standard incidents retain attachments for 5 years; CAPA records retain them for 7 years. Attachment downloads require authentication — no public URLs are ever generated.
- **Offline storage cap:** the Flutter app prunes local incident records older than 90 days to bound on-device storage. The cloud copy is always the full record.
- **Conflict resolution:** if the same incident is modified by two users while offline, the later-arriving sync wins and both versions are appended to the audit trail.
- **SMS gateway:** Twilio is the primary gateway. A local Bangladesh gateway provides lower latency and cost as a secondary route. Delivery status is tracked per message; failed SMS falls back to push notification.
- **Freemium constraint:** the Free plan limits incident reporting to Low severity only. Critical and High severity incidents, CAPA, and compliance exports require Starter plan or above.
