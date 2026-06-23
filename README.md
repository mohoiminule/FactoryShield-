# FactoryShield

> Purpose-built incident management for the Ready-Made Garment (RMG) sector.

FactoryShield is a cloud-hosted SaaS platform that enables garment factories in Bangladesh to report, track, escalate, and close safety and operational incidents — leaving a complete, buyer-ready audit trail that satisfies RSC and NIRAPON compliance requirements.

## What it does

- **Zero-friction worker reporting** — floor workers scan a zone QR code and submit in Bengali, no app install or login required
- **Structured incident lifecycle** — Reported → Acknowledged → In Progress → Verified → Closed, with every transition timestamped in a non-editable audit trail
- **Automatic severity assignment** — severity is system-assigned from the incident type; reporters cannot under-categorise a critical event
- **Three-tier escalation** — SLA-based escalation to supervisor → production manager → safety officer / GM when windows are missed
- **RSC & NIRAPON compliance** — native-format report export as PDF and Excel
- **Offline-first** — Flutter mobile app (Drift/SQLite) and QR PWA (service worker + IndexedDB) both work without internet

## Stack

| Layer | Technology |
|---|---|
| Mobile app | Flutter (Dart) — Android + iOS |
| Web dashboard | React + TypeScript |
| QR reporting form | PWA (lightweight JS, offline-capable) |
| Backend API | Node.js + TypeScript |
| Database | PostgreSQL (row-level security, multi-tenant) |
| Push notifications | FCM (Android) + APNs (iOS) |
| SMS | Twilio + local Bangladesh gateway |
| File storage | Self-hosted, S3-compatible, AES-256 at rest |

## Market

Bangladesh RMG sector — ~4,500 export-oriented factories, 4 million+ workers. Compliance frameworks: [RSC](https://rsc-bd.org) · [NIRAPON](https://nirapon.org).

## Development

Issues are tracked in [GitHub Issues](https://github.com/mohoiminule/FactoryShield-/issues) and labelled `ready-for-agent` when fully specified and ready to implement.

The full PRD is in [`docs/PRD-agent.md`](docs/PRD-agent.md).

## Roadmap

| Phase | Months | Focus |
|---|---|---|
| 1 — MVP | 1–4 | QR reporting, incident workflow, escalation, offline sync, push/SMS/email, Flutter app, basic dashboard |
| 2 — Growth | 5–8 | CAPA management, RSC/NIRAPON export, open REST API, webhooks, compliance reporting |
| 3 — Enterprise | 9–12 | Cross-factory dashboard, executive reporting, custom compliance templates, group features |

## Pricing

Per-factory subscription — not per-seat.

| Plan | Price | Key limits |
|---|---|---|
| Free | $0/mo | Low severity only, 3 zones, 1 admin, 30-day history |
| Starter | $99/mo | All severities, unlimited zones, 5 admins, 1-year history |
| Growth | $249/mo | CAPA, RSC/NIRAPON export, API, Google SSO, 5-year history |
| Enterprise | $499+/mo | Unlimited factories, cross-factory dashboard, 7-year history |

---

*Confidential — For Development Use*
