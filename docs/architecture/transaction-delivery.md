# Transaction delivery and event dispatch

Status: **accepted**, not implemented. Decided in [`add-appservice-bot-foundation`](../../openspec/changes/add-appservice-bot-foundation/design.md), decisions D3 and D4.

## Context

The homeserver pushes events to the application service in transactions (`PUT /_matrix/app/v1/transactions/{txnId}`). It retries a transaction until it gets a `200`, and it sends transactions one after another. Events need handling concurrently for many virtual users, but the order within a room matters: a member joins, then speaks.

## Decision

**Claim, enqueue, acknowledge.** `ReceiveTransactionUseCase`:
1. calls `ProcessedTransactionStore.claim(txnId)`. An id already claimed returns success at once, which covers both retries and concurrent duplicates;
2. wraps each event in a `BotEvent`, with its targets and own-event flags;
3. enqueues the events on the dispatcher;
4. returns, and the endpoint answers `200 {}`.

If step 2 or 3 fails, for example because the dispatcher is shutting down, the id is released and the endpoint answers `500` or `503`, so the homeserver retries.

**Delivery semantics: at most once per running instance.** Events are acknowledged before the handlers run. If the process crashes, events that are queued but not yet handled are lost.

**Dispatcher.** `EventDispatcher` is pure Java in the application layer, with an injected executor (virtual threads):
- it keeps one tail `CompletableFuture` per room, and each event chains on the tail of its room;
- different rooms run in parallel;
- within one event, the matching handlers run one after another;
- every handler call is isolated: an exception is logged with the event id and the handler name, and the next handlers and events go on;
- shutdown stops accepting transactions (`503`) and waits for the room chains up to `matrix.bot.shutdown-timeout` (default 30 s).

## Alternatives

- **Acknowledge after all handlers finish (at least once)**: rejected. Synapse sends transactions sequentially, so one slow handler would stall all traffic for the application service, and handler failures would turn into homeserver retries. A durable "acknowledge after persist" mode can come with the JDBC store without changing the ports.
- **Handlers of one event run in parallel**: rejected. It complicates the per-room ordering guarantee for little gain.
- **One global ordered queue**: rejected. Matrix has no global order across rooms, and a single queue would serialize all virtual users.

## Consequences

- The homeserver gets fast answers, whatever the handlers do.
- A crash can lose queued events. This is documented, and the JDBC store change can address it.
- A stuck handler grows the backlog of its room. The backlog is logged above a threshold; back-pressure (`503` above a global limit) is a later improvement.
- With the in-memory store, a transaction re-sent after a restart is dispatched again.
- Two bot instances on one registration are not supported.

## Sources

- [Application Service API: pushing events](https://spec.matrix.org/latest/application-service-api/#pushing-events)
