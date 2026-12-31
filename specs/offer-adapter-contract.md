# Offer adapter contract

## Purpose

Define a provider-neutral interface for offer integrations. This document is a starting point; confirm the final contract before implementation.

## Expected responsibilities

An adapter should:

- Translate provider-specific payloads into normalized internal events.
- Validate required fields and reject malformed input.
- Preserve provider transaction references for deduplication and reconciliation.
- Avoid logging credentials or unnecessary personal information.
- Return explicit, typed errors for retryable and non-retryable failures.

## Suggested operations

- `parsePostback(request)` — authenticate and normalize an inbound postback.
- `getOffer(offerReference)` — retrieve offer details when supported.
- `healthCheck()` — report provider connectivity when supported.

## Normalized event

See [postback-sample.json](postback-sample.json) for an illustrative payload. The sample is not a provider specification and contains no real transaction data.

## Decisions required

Document signature verification, timestamp tolerance, idempotency, retry behavior, rate limits, provider status mapping, currency handling, and versioning for each provider.
