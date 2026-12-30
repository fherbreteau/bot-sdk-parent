# Event handlers and `@MatrixEventHandler`

Status: **accepted**, not implemented. Decided in [`add-appservice-bot-foundation`](../../openspec/changes/add-appservice-bot-foundation/design.md), decisions D2 and D11.

## Context

Bot developers need a simple way to react to events. The core must stay framework-free, yet Spring users expect annotated methods.

## Decision

- **Plain-Java contract**: the application layer defines `MatrixEventHandler { HandlerFilter filter(); void handle(BotEvent event, EventContext context); }`.
  - `HandlerFilter` restricts events by type, by room, and to events that target a virtual user. Handlers can opt in to the bot's own events, which are skipped by default.
  - `EventContext` gives the targeted virtual users, the own-event flags and the messaging facade.
- **Annotation**: `@MatrixEventHandler(types, rooms, targetedOnly, includeOwnEvents)` on a method of a Spring bean.

  ```java
  @MatrixEventHandler(types = "m.room.message", targetedOnly = true)
  void onMessage(BotEvent event, EventContext context) { ... }
  ```

  - A `BeanPostProcessor` in the autoconfigure module finds the annotated methods and checks their parameters. The supported parameters are any combination of `BotEvent` and `EventContext`. Any other parameter fails startup with the class, method and parameter names.
  - Each method is adapted into a `MatrixEventHandler` with a `MethodHandle`.
- **Registration**: beans implementing the interface and adapted annotated methods form one handler list, ordered with `@Order`. Both kinds follow the same filtering, ordering and failure-isolation rules (see [transaction-delivery.md](transaction-delivery.md)).

## Alternatives

- **Interfaces only**: rejected. Annotations are the idiomatic Spring style and avoid one class per handler.
- **Republishing events as Spring `ApplicationEvent`s for `@EventListener`**: rejected. It loses the per-room ordering and the handler filters, and it ties the dispatch to the Spring event bus.

## Consequences

- Handlers can be unit-tested as plain objects.
- Signature errors are detected at startup, not when the first event arrives.
