# SOIC — Edge Runtime & Real-Time Architecture

## 1. Design Principles

Clinical environments present three simultaneous engineering constraints:
1. **Zero silent data loss** when multiple staff members view or edit schedules and prescriptions concurrently.
2. **Zero PII leakage** in real-time signaling channels, logs, or cached assets.
3. **Predictable operational cost** on serverless edge databases by avoiding aggressive short-interval polling.

## 2. Edge Execution Stack

* **Frontend:** React 19, TypeScript, Vite, Tailwind CSS + dedicated print stylesheets for physical clinical prescription formats.
* **Backend:** Cloudflare Workers serving authenticated API endpoints with prepared SQL statements via Drizzle ORM over Cloudflare D1 (SQLite).
* **Authentication:** Isolated multi-user staff access gateway with session management and login rate limiting.

## 3. Zero-PII Real-Time Signaling Pattern

Instead of broadcasting clinical payloads over WebSockets or polling the database every few seconds:
1. A client submits an authenticated mutation to the Edge API.
2. Once the D1 SQLite transaction commits, the API sends a minimal module-level invalidation ping (e.g., *calendar updated*, *chat updated*) to a **Cloudflare Durable Object**.
3. Connected clinical workstations receive the lightweight signal and trigger a targeted authenticated refetch only for the affected view.

This guarantees that **no medical record or patient identifier ever traverses the broadcast bus** while keeping read amplification tightly bounded.

## 4. Environment Isolation

Production, staging/testing, and experimental modules (such as pharmacy inventory prototypes, LAN fallback bridges, and automated scheduling bots) operate on strictly separated databases and worker deployments. Automated verification runs exclusively against synthetic test data in isolated browser sessions prior to any release promotion.
