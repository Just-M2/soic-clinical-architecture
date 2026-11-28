# SOIC — Clinical Operations & Medical Imaging Architecture (Public Technical Overview)

[![Production](https://img.shields.io/badge/Deployment-Active_Production_(Private_Domain)-0ea5e9)](#security--privacy-notice)
[![Stack](https://img.shields.io/badge/Stack-React_19_%7C_TypeScript_%7C_Cloudflare_Workers_%7C_D1-f38020)](#system-architecture)
[![Real-Time](https://img.shields.io/badge/Sync-Durable_Objects_%2B_Optimistic_Concurrency-22c55e)](#data-integrity--invariants)
[![Privacy](https://img.shields.io/badge/Security-Sanitized_Public_Architecture_Only-red)](#security--privacy-notice)

> **Public architectural documentation for SOIC (*Sistema de Operación Integral Clínica*), an active production web platform for outpatient clinical scheduling, electronic prescription workflows, laboratory quoting/payments, and PDF/DICOM medical document visualization.**

---

## Security & Privacy Notice

> [!IMPORTANT]
> **SOIC is an active production clinical platform** deployed on a private clinical domain (omitted intentionally for operational security).
> To strictly protect patient confidentiality, staff credentials, and production infrastructure, **this repository contains only sanitized architectural specifications and engineering design patterns**. No source code, database identifiers, authentication secrets, backups, or clinical data are published here.

---

## System Architecture

SOIC is built on an edge-native, serverless architecture designed for high reliability, low-latency multi-user clinical workflows, and strict transactional integrity:

```mermaid
flowchart LR
    UI["Clinical Web Client<br/>(React 19 + TypeScript + Vite)"]
    AUTH["Staff Access & Session Layer<br/>(HTTP-only Sessions + Rate Limits)"]
    API["Edge API Workers<br/>(Cloudflare Workers + Drizzle ORM)"]
    DB["Transactional Database<br/>(Cloudflare D1 / SQLite)"]
    DO["Real-Time Coordinator<br/>(Durable Objects Event Bus)"]
    VIZ["Medical Document Viewer<br/>(viz-soic: PDF / DICOM)"]

    UI --> AUTH --> API
    API --> DB
    API -->|"Write Notification (No PII)"| DO
    DO -->|"Lightweight Invalidation Push"| UI
    UI -.-> VIZ
```

### Key Technical Modules

| Module | Architectural Responsibility |
| :--- | :--- |
| **Clinical Scheduling** | Multi-area weekly calendar (Consultation, Triage, Laboratory sampling) with logical cancellation, overlap validation per clinical area, and non-destructive history. |
| **Electronic Prescriptions** | Structured JSON clinical capture with **optimistic concurrency control** (revision checks that reject stale overwrites across concurrent staff sessions) and print-ready CSS layouts. |
| **Canonical Patient Identity** | Immutable canonical patient records with explicit alias mapping (`patient_aliases`) and auditable identity-repair logs (`patient_identity_repairs`) to prevent homonym collisions. |
| **Laboratory Quotes & Payments** | Price-catalog snapshots at quote time paired with additive, idempotent payment receipts stored in integer cents to guarantee zero double-charging or overpayment. |
| **Event-Driven Real-Time Sync** | Successful database writes emit **zero-PII invalidation signals** through a Durable Object coordinator, avoiding high-frequency polling loops while keeping active clinical stations synchronized. |
| **Medical Imaging (`viz-soic`)** | Companion module for client-side inspection of clinical PDFs and **DICOM** imaging studies. |
| **LAN / Offline Continuity** | Transactional outbox design (`offline_operations`) recording idempotency keys in the same database transaction as clinical writes for intermittent-connectivity resilience. |

---

## Documentation Index

* [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Edge runtime topology, real-time signaling, and separation of production vs. staging environments.
* [docs/DATA_INVARIANTS.md](docs/DATA_INVARIANTS.md) — Relational integrity rules, optimistic locking, canonical identity preservation, and integer-cent financial accounting.

---

## Human-Directed AI-Assisted Engineering

Architected, deployed, and maintained in production by **Yeltsin Jaitovich Martínez Martínez** (UNAM – FES Aragón). System design, clinical invariants, and release verification are strictly human-directed and tested with synthetic datasets in isolated browser suites; implementation and architectural auditing were accelerated with agentic AI engineering workflows (**Gemini / Antigravity**, **Codex / ChatGPT**, and **DeepSeek Harness**).
