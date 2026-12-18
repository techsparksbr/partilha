# Partilha

**Local-first double-entry ledger and deterministic revenue split engine.**

> Built by [TechSparks](https://github.com/techsparksbr) — *Status: Pre-code / v0.1 Planning*

---

## Why Partilha?

Early-stage SaaS, micro-SaaS, and multi-party platforms often face an awkward choice:
- Build fragile, mutable balance updates (`UPDATE balance = ...`) that break auditability under refunds, partial payouts, rounding residuals, and retries.
- Adopt heavy enterprise financial systems long before they need them.

**Partilha** bridges that gap with a lightweight, append-only double-entry ledger core, deterministic split rules, idempotency keys, and an outbox pattern for reliable webhooks—running out of the box with **PostgreSQL** or **in-memory** for fast local testing.

## Core Design Goals

- **Append-only double-entry ledger:** Every credit, debit, refund, and adjustment is an immutable entry (`sum(debits) == sum(credits)`).
- **Deterministic split engine:** Support for percentage, fixed, capped splits, and explicit rounding residual handling.
- **Idempotency by default:** Safe retries for webhook and API integrations.
- **Outbox pattern:** Reliable event publishing without distributed transaction headaches.
- **Local-first DX:** Run the full test suite and simulations locally with zero external dependencies.

## Roadmap (v0.1)

- [ ] Core domain model (`Account`, `Entry`, `Transaction`, `SplitRule`)
- [ ] In-memory adapter & deterministic rounding tests
- [ ] PostgreSQL adapter with strict constraints & migrations
- [ ] Outbox pattern + webhook dispatcher sample
- [ ] Runnable 60-second Docker Compose demo (sale, fee, split, refund)
- [ ] Comprehensive documentation of financial invariants

## How Claude Sponsorship Accelerates Partilha

We plan to use the subscription to accelerate the initial v0.1 build by:
- Designing and stress-testing edge cases in financial invariants (rounding, partial refunds, idempotency).
- Generating thorough unit/integration test suites and property-based test scenarios.
- Reviewing architecture docs, API ergonomics, and contributor guides.
- Creating clear starter examples and `good first issue` specs for new contributors.

## Contributing

Partilha is currently in the planning phase. Contributions, feedback on the architecture, and suggestions are very welcome—feel free to open an issue or start a discussion.

## License

[MIT](./LICENSE) © TechSparks
