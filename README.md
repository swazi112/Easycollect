# EasyCollecte — Digital Milk Collection Platform

> Replacing paper collection slips with an offline-resilient Android POS system, connecting field dairy agents directly to cloud back-office analytics across remote agricultural regions.

---

## Executive Summary

**EasyCollecte** is a full-stack digital transformation platform for the dairy collection industry. Built for **Elemtiez** by ATS, it digitizes the milk collection workflow across distributed agricultural areas — from the moment a field agent arrives at a producer's farm to the moment the dairy's regional manager reviews the day's yield on a cloud dashboard.

The platform solves the industry's two most costly operational problems:

1. **Data accuracy at collection** — Paper collection slips are lost, illegible, and impossible to verify in real time. Quantity fraud and duplicate recording go undetected until end-of-month reconciliation.
2. **Logistics blindness** — Managers have no visibility into how much milk is in transit until trucks return to the dairy. Route performance, agent productivity, and session totals are unknown until manual counting is complete.

**Key ROI drivers:**

- Milk quantity recorded with **enforced precision** (0.1L increments, 0–1000L range) — no rounding, no illegible handwriting
- **Zero duplicate collection slips possible** — unique bon numbers enforced at device and server level simultaneously
- Field agent identity **cryptographically locked** to each record at creation — not self-reported at sync
- Regional managers see **live session totals per truck, per sector, per period** as data syncs from the field
- **Full operation with zero connectivity** — agents collect all day offline; data reaches the cloud when network is available

---

## The Challenge

### Agricultural Field Conditions

Milk collection routes in North and West Africa traverse rural terrain where standard software assumptions fail entirely:

- **Connectivity** — Collection points are farms and villages with no reliable cellular signal. 2G coverage is intermittent at best. An always-online application is non-functional in this environment.
- **Hardware** — Agents use ruggedized Android POS terminals, not smartphones. These devices have built-in 58mm thermal printers but no guarantee of continuous network access.
- **Environment** — Dust, heat, and physical handling mean software must be resilient to abrupt shutdowns, restarted devices, and interrupted sync operations without losing or duplicating data.
- **Scale** — A single dairy cooperative may have **2,500+ registered milk producers** across multiple sectors, served by a fleet of collection trucks running morning and evening routes every day.
- **Fraud vectors** — Without a digital system, an agent can re-submit the same paper bon twice, inflate quantities, or attribute collections to the wrong producer. Detection only happens weeks later during audits.

### Business Requirements

| Requirement | Constraint |
|---|---|
| Offline collection | 100% of features must work with no network |
| Thermal printing | ESC/POS receipt on 58mm paper, immediately on save |
| Duplicate prevention | Same bon number must be physically impossible to record twice |
| Agent accountability | Agent identity must be captured at write time, not sync time |
| Fleet management | 24 trucks assigned to sectors — agents cannot collect outside their route |
| Cloud analytics | Managers need session totals by truck, sector, agent, and period |
| Data integrity | Synced records must be immutable — no post-hoc editing from the field |
| Scalability | Must handle 2,589+ producers without network lookups during collection |

---

## Technical Architecture

### System Overview

```
┌───────────────────────────────────────────────────────────────┐
│                    FIELD LAYER                                │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │           Android POS Terminal                       │    │
│  │                                                      │    │
│  │  ┌────────────┐   ┌─────────────┐  ┌─────────────┐  │    │
│  │  │  Jetpack   │   │    Room     │  │  ESC/POS    │  │    │
│  │  │  Compose   │──▶│  SQLite DB  │  │  Printer    │  │    │
│  │  │    UI      │   │  (offline)  │  │ (Bluetooth) │  │    │
│  │  └────────────┘   └──────┬──────┘  └─────────────┘  │    │
│  │                          │                           │    │
│  │  ┌────────────────────────▼──────────────────────┐   │    │
│  │  │              WorkManager (SyncWorker)          │   │    │
│  │  │  • 3 retries • 5-min backoff • batch 50 max   │   │    │
│  │  └───────────────────────┬───────────────────────┘   │    │
│  └──────────────────────────┼────────────────────────┘   │    │
└─────────────────────────────┼─────────────────────────────┘
                              │ HTTPS / 2G/3G/WiFi
                              ▼
┌───────────────────────────────────────────────────────────────┐
│                    CLOUD API LAYER                            │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │     Node.js / Express — AlwaysData (Unix Socket)     │    │
│  │                                                      │    │
│  │  POST /collections/sync  → Idempotent Upsert (UUID)  │    │
│  │  GET  /producers         → Master data (2,589)       │    │
│  │  GET  /trucks            → Fleet data (24 vehicles)  │    │
│  │  GET  /collections/summary → Session aggregations    │    │
│  │  POST /auth/login        → JWT (24h, auto-refresh)   │    │
│  └──────────────────┬───────────────────────────────────┘    │
│                     │                                         │
│  ┌──────────────────▼───────────────────────────────────┐    │
│  │         PostgreSQL Database                           │    │
│  │                                                       │    │
│  │  collections • producers • trucks • sectors          │    │
│  │  routes • users (ADMIN / GERANT / CHAUFFEUR)         │    │
│  └───────────────────────────────────────────────────────┘   │
└───────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌───────────────────────────────────────────────────────────────┐
│                    BACK-OFFICE LAYER                          │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │         React Web Front-Office (Vite + Tailwind)     │    │
│  │                                                      │    │
│  │  📊 Session Dashboard   — by truck / sector / agent  │    │
│  │  📋 Collection History  — per collection drill-down  │    │
│  │  👤 User Management     — agents, roles, routes      │    │
│  │  📤 Data Export         — CSV for ERP integration    │    │
│  └──────────────────────────────────────────────────────┘    │
└───────────────────────────────────────────────────────────────┘
```

### Android POS App — Offline-First Architecture

The Android application is built on **MVVM + Clean Architecture** with Kotlin and Jetpack Compose, targeting API 28+ (Android 9.0).

**Data capture flow (zero network required):**
1. Agent authenticates via JWT — credentials cached in DataStore for offline re-auth
2. Reference data (producers, trucks, sectors, routes) pre-loaded to Room at first login
3. Agent selects producer from local cache, enters quantity + bon number + analysis result
4. App validates: quantity range (0.1–1000L), bon number uniqueness (Room `UNIQUE` constraint)
5. Record saved to Room with `status = PENDING` and a device-generated UUID
6. Thermal receipt printed immediately via ESC/POS over Bluetooth (58mm format)
7. WorkManager queues background sync — operates independently of app lifecycle

**Sync pipeline:**
- Immediate sync attempt after each save if network is detected
- WorkManager guarantees re-execution after device reboot or app termination
- Batches up to 50 records per HTTP request — optimized for 2G packet sizes
- Server responds with `serverId` per record → Room marks record `SYNCED` (immutable)
- Failed records enter `ERROR` state — visible to agent, retryable, still editable until synced

### ESC/POS Thermal Printing

- **Protocol**: ESC/POS binary command set over Bluetooth RFCOMM
- **Format**: 58mm receipt paper — portable field printers
- **Printer abstraction**: `PrinterService.kt` is isolated from business logic. Swapping to a manufacturer SDK (Sunmi, PAX, Telpo, Rongta) requires modifying one file only
- **Receipt includes**: ATS logo, company header, date/time/period, bon number (bold), producer identity, agent identity, quantity (bold, double-height), milk analysis, UUID if unsynced
- **Receipt excludes**: Price — deliberately omitted. Payment is validated against cloud data, not field receipts, preventing agents from printing inflated prices

### Cloud API — Idempotent Design for Unreliable Networks

The collection sync endpoint uses **PostgreSQL `ON CONFLICT (local_id) DO UPDATE`** — a UUID-keyed upsert. If a device loses connectivity mid-POST and retransmits the same batch, no duplicate records are created. Each re-submission updates only mutable fields (quantity, bon number, analysis) while preserving the original identity and timestamp.

All sync operations run inside **database transactions** — a batch of 50 collections either fully commits or fully rolls back. No partial writes reach the database.

### Back-Office Analytics

The Session Summary view aggregates raw collections into **operational sessions** — the unit of work that matches a field supervisor's paper manifest:

```
For each (date, period, sector, truck, agent):
  → bon_debut to bon_fin (bon number range used)
  → nb_bons (count of individual collections)
  → total_quantite (sum of liters collected)
```

This directly answers the manager's operational question: *"How much milk did truck C003 bring from sector S002 this morning, and does it match the bon range the agent left with?"*

---

## Impact

### Operational Efficiency

| Area | Before | After |
|---|---|---|
| Collection recording | Paper bon, handwritten, no validation | Structured digital form, mandatory fields, range-enforced |
| Producer identification | Agent writes name manually — errors common | Selected from 2,589-entry validated list |
| Receipt printing | Manual handwriting on carbon copy slips | Instant ESC/POS thermal receipt on save |
| Duplicate bons | Common — paper slips re-used or duplicated | Physically impossible — enforced at device + server |
| Session reconciliation | Manual counting of paper slips on truck return | Live aggregate query — available during collection |
| Agent accountability | Disputed — "I didn't write that" | Cryptographic — JWT identity stamped at write time |
| Logistics visibility | Zero — until trucks return to dairy | Real-time session totals per truck/sector as sync occurs |

### Fraud Prevention

- **Bon number uniqueness** — a physical collection slip can only be registered once, period.
- **Agent identity at creation** — captured from the active JWT session at the moment of save, not reported at sync. Delegation or impersonation is structurally impossible.
- **Immutable synced records** — field agents cannot alter data after it reaches the cloud. All corrections go through the Gérant with full visibility.
- **Sector/truck assignment** — agents are pre-assigned their route in the back-office. Unauthorized collections outside the assigned sector are immediately visible in dashboard anomalies.
- **Bon counter audit trail** — the server tracks each agent's cumulative bon count. Gaps in the sequence flag potential unrecorded collections.

### Cost Reduction

- **Eliminated paper slip management** — no printing, distributing, collecting, and manually counting carbon copy slips across 2,589 producers
- **Reduced reconciliation time** — session summaries are generated by a single database query instead of hours of manual counting
- **Prevented quantity fraud** — accurate digital recording recovers volume that was previously under-declared or over-declared
- **No specialized hardware cost** — the app runs on the same Android POS terminals the dairy already owns for other operations

### Data-Driven Management

- **Morning vs. Evening split** (`MATIN`/`SOIR`) — tracks yield by production period, matching the dairy's processing schedule
- **Per-sector performance** — identifies underperforming collection zones or irregular volume patterns
- **Agent productivity metrics** — collections per session, volume per agent, sync compliance rate
- **ERP integration path** — producer IDs match the external system's reference (`LCLI.drelnum`), enabling direct export to the dairy's accounting or payment platform

---

## Technology Stack

| Component | Technology | Why |
|---|---|---|
| Android App | **Kotlin** + MVVM + Clean Architecture | Type-safe, testable, maintainable across the app lifecycle |
| UI | **Jetpack Compose** + Material 3 | Modern, touch-optimized UI for POS hardware screens |
| Local DB | **Room** (SQLite) | Offline-first persistence with compile-time query validation |
| Background Sync | **WorkManager** | Guaranteed execution across device reboots and app kills |
| HTTP | **Retrofit** + OkHttp + AuthInterceptor | JWT auto-injection, HTTP logging for field debugging |
| DI | **Hilt** | Modular architecture, simplified testing |
| Thermal Printing | **ESC/POS** over Bluetooth RFCOMM | Universal protocol — hardware-agnostic |
| Backend | **Node.js** + Express | Lightweight REST API, rapid route development |
| Database | **PostgreSQL** | ACID transactions for idempotent upsert safety |
| Web Dashboard | **React** + Vite + Tailwind CSS | Fast SPA with responsive table views |
| Hosting | **AlwaysData** (Unix socket) | Managed Node.js hosting, low operational overhead |
| Auth | **JWT** + **bcrypt** | Stateless API auth, secure password storage |

---

## Confidentiality Notice

> **⚠️ This repository is a public case study and does not contain proprietary source code.**
>
> The software described in this document was developed under a Non-Disclosure Agreement (NDA). All source code, database schemas, API specifications, Android application binaries, and deployment configurations remain the intellectual property of the commissioning organization and ATS, and are housed in private repositories.
>
> This case study is published with authorization for the purpose of demonstrating technical architecture, engineering methodology, and business impact at a conceptual level.
>
> **For technical architecture walkthroughs, live demonstrations, or partnership inquiries, please contact:**
>
> 📧 **sassikarim11@gmail.com**
> 🔗 **[Karim Sassi — LinkedIn](https://www.linkedin.com/in/karim-sassi-581663252/)**

---

## License

This case study document is published under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). You may share it with attribution, but you may not modify it or use it commercially.

---

<p align="center">
  <strong>Built by ATS</strong> — Field-ready technology for African agribusiness
</p>
