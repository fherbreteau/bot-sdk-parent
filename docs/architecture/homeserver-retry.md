# Retry of homeserver calls

Status: **accepted**, not implemented. Decided in [`add-appservice-bot-foundation`](../../openspec/changes/add-appservice-bot-foundation/design.md), decision D8.

## Context

A bot acting for many users quickly hits homeserver rate limits (`M_LIMIT_EXCEEDED`), and network failures happen. `matrix-sdk-parent` raises `RateLimitMatrixException` (with `retryAfterMs()`) and `TransportMatrixException`, but it does not retry. Bot developers should not have to write retry logic, yet they must be able to change it.

## Decision

Retries live in the Matrix client adapter (`bot-sdk-adapter-matrix-client`), not in the application layer or in bot code.

- **Contract**: `HomeserverRetryPolicy`, defined in the adapter. Given the call kind (idempotent or not), the attempt number and the failure, it returns "retry after a delay" or "give up".
- **Default policy**: `DefaultHomeserverRetryPolicy`, with 5 attempts, a 1 s default delay and a 30 s maximum delay.
  - **Rate limit** (`M_LIMIT_EXCEEDED`, HTTP 429): every call is retried. A delay advertised by the homeserver (`retry_after_ms`) is **always honoured in full, never shortened or capped**, even above the maximum delay, because retrying earlier would be rate limited again. Without an advertised delay, the policy waits for the default delay.
  - **Transient failure** (network error, timeout, HTTP 502, 503 or 504): only idempotent calls are retried, with exponential backoff from the default delay. Idempotent calls are the event and state `PUT`s with a transaction id and the profile `PUT`s. Registration, join, leave and invite are not retried on transient failures.
  - The maximum delay caps only the delays the policy computes itself.
  - Other failures are never retried.
- **Mechanism**: `RetryingHomeserverGateway` decorates the gateway. It catches `matrix-core` exceptions before their translation into domain exceptions, so the policy sees the errcode, the HTTP status and the advertised delay. A retried send reuses its transaction id, so it cannot duplicate an event. Sleeping uses an injectable `Sleeper`.
- **Replacement**: an application bean of type `HomeserverRetryPolicy` replaces the default (`@ConditionalOnMissingBean`). `matrix.bot.retry.enabled=false` disables retries. Replacing the whole `HomeserverGateway` bean gives full control.
- **Configuration**: `matrix.bot.retry.max-attempts`, `default-delay` and `max-delay`.

## Alternatives

- **Retry in the application layer**: rejected. Every use case (actions, registration, query provisioning) would have to apply it, and the application only sees translated domain exceptions, without the HTTP details.
- **Retry in a custom `Transport` of `matrix-sdk-parent`**: rejected. That level does not know which calls are idempotent, and bots could not configure it.
- **Capping the advertised delay at the maximum delay**: rejected. It would retry before the homeserver allows it, causing a new rate limit and wasting attempts.

## Consequences

- Bot code only sees a rate-limit error once the attempts are exhausted.
- A long advertised delay blocks the calling virtual thread, and therefore the later events of the same room. The rate limit is logged with its delay. A bot that prefers to fail fast replaces the policy or disables retries.

## Sources

- [Client-Server API: rate limiting](https://spec.matrix.org/latest/client-server-api/#rate-limiting)
- [Transaction identifiers](https://spec.matrix.org/latest/client-server-api/#transaction-identifiers)
