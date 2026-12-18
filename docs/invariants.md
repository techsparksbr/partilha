# Financial Invariants

Every change to **Partilha** must preserve these non-negotiable rules:

1. **Zero-Sum Transactions:** Every committed transaction must satisfy `sum(debits) == sum(credits)`.
2. **Append-Only History:** Ledger entries are never updated or deleted. Corrections, refunds, and reversals are recorded as new compensating transactions.
3. **Integer Minor Units:** Monetary values are stored and calculated in minor units (e.g., cents) to avoid floating-point drift.
4. **Deterministic Rounding:** Split calculations that produce fractional remainders must always assign the residual according to an explicit, reproducible rule.
5. **Idempotency Guarantee:** Re-submitting the same idempotency key returns the original result without duplicating ledger entries.
6. **Atomic Event Recording:** Domain events (via the outbox table) are persisted in the same transaction as the ledger entries they describe.
