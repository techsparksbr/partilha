# Architecture Overview (v0.1 Draft)

**Partilha** is designed as a lightweight, modular, local-first double-entry ledger and revenue split engine.

## Core Modules

1. **Ledger Engine (`src/core`)**
   - Immutable, append-only `Transaction` and `Entry` records.
   - Balanced postings enforced at transaction boundary (`sum(debits) == sum(credits)`).
   - Built-in idempotency key support for safe retries.

2. **Split Engine (`src/split`)**
   - Deterministic rule evaluation: percentage, fixed amount, and capped shares.
   - Explicit rounding residual policy (e.g., assign remainder to primary/platform account or largest remainder method).

3. **Persistence Adapters**
   - **In-Memory Adapter:** Zero-dependency adapter for fast local development and unit testing.
   - **PostgreSQL Adapter:** Transactional storage with strict database-level constraints and migrations.

4. **Outbox & Events**
   - Writes domain events inside the same database transaction as ledger postings.
   - Asynchronous dispatcher publishes webhooks reliably without distributed transactions.
