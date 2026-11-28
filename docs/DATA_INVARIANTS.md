# SOIC — Clinical Data Integrity & Invariants

All mutations in SOIC obey strict relational and transactional invariants designed to prevent clinical or financial corruption:

1. **Canonical Identity & Homonym Protection:**
   - Patient records maintain an immutable canonical identifier.
   - Historical merges are recorded in an explicit alias table rather than deleting records, and name corrections are audited without retroactively mutating previously issued prescriptions.
2. **Monotonic Clinical Identifiers:**
   - Patient and prescription folios are generated from entity-scoped, period-scoped atomic sequences that are never reused or renumbered.
3. **Optimistic Concurrency on Prescriptions:**
   - Every prescription carries a revision token and timestamp. Concurrent updates carrying an outdated revision are rejected rather than silently overwriting another clinician's session.
4. **Logical Cancellation (No Hard Deletes):**
   - Appointments are cancelled via state transitions, freeing calendar slots while preserving clinical traceability and links to laboratory quotes.
5. **Idempotent Financial Ledger (Integer Cents):**
   - Laboratory quotes snapshot catalog pricing at creation time so future catalog edits never alter open balances.
   - Payments are stored as additive, idempotent receipts in integer cents, enforcing non-negative balances and preventing duplicate charges or overpayments.
6. **Transactional Outbox for Offline Operations:**
   - Offline-capable workflows record operation idempotency receipts inside the **exact same database transaction** as the clinical write, ensuring at-most-once execution upon reconnection.
