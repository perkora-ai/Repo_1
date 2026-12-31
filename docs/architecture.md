# Architecture

## Intended module boundaries

The scaffold separates backend responsibilities into focused modules:

- **adapters** — provider-specific integration and normalization.
- **ledger** — durable records of account activity and balance changes.
- **webhooks** — inbound event verification, validation, and dispatch.
- **payouts** — payout orchestration and provider integration.

The database outline lives in [backend/schema.sql](../backend/schema.sql). Interface expectations for offer integrations are documented in [specs/offer-adapter-contract.md](../specs/offer-adapter-contract.md).

## Request and event flow (conceptual)

1. An adapter communicates with an external offer provider.
2. An inbound webhook is authenticated and validated.
3. A normalized event is passed to the ledger.
4. The ledger applies an idempotent accounting operation.
5. Eligible payout requests are handled by the payouts module.

This flow is a proposed boundary map only. It does not specify production behavior, guarantees, or provider-specific details.

## Open design decisions

- Authentication and authorization model.
- Event signature and replay-protection requirements.
- Idempotency key format and retention.
- Ledger correction and reconciliation policy.
- Payout eligibility, review, and failure handling.
- Observability, alerting, and data-retention requirements.
