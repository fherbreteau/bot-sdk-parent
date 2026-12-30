# Architecture

!!! warning "Planned"
    This page describes the accepted design of `add-appservice-bot-foundation`, which is not implemented yet — see the [roadmap](roadmap.md).

The SDK follows a **hexagonal architecture**, also called ports and adapters. The core holds the bot logic: virtual users, event routing and actions. It does not depend on Spring, on HTTP, or on the Matrix client implementation. Everything technical is an adapter plugged into a port, and the default adapters can be replaced.

The detailed decisions are recorded in the [architecture decision records](https://github.com/fherbreteau/bot-sdk-parent/tree/main/docs/architecture) of the repository.

## Layers

```text
                ┌──────────────────────────────────────────────┐
  homeserver ──►│ inbound adapter: Application Service API     │
  (HTTP push)   │ (bot-sdk-adapter-appservice-web)             │
                └───────────────┬──────────────────────────────┘
                                │ inbound ports (use cases)
                ┌───────────────▼──────────────────────────────┐
                │ application: use cases, dispatcher, bot SPI  │◄── your handlers
                │ (bot-sdk-application)                        │    and strategies
                │   domain: virtual users, events, targeting   │
                │   (bot-sdk-domain, on top of matrix-model)   │
                └───────┬───────────────────────────┬──────────┘
                        │ outbound ports            │ outbound ports
                ┌───────▼───────────────┐   ┌───────▼──────────────────┐
  homeserver ◄──│ Matrix client adapter │   │ state store adapter      │
  (C-S API)     │ (matrix-sdk-parent,   │   │ (in memory; JDBC planned)│
                │  retry policy)        │   └──────────────────────────┘
                └───────────────────────┘
```

The Spring Boot auto-configuration wires the adapters to the ports. It is the only layer that knows Spring.

## Modules

| Module | Role |
|---|---|
| `bot-sdk-domain` | Domain model: namespaces and virtual-user policy, bot events, targeting rules. Depends only on `matrix-model`. |
| `bot-sdk-application` | Use cases, ports and the bot SPI: event handlers and query strategies. |
| `bot-sdk-adapter-matrix-client` | Calls to the homeserver through `matrix-sdk-parent`, with a replaceable retry policy for rate limits and transient failures. |
| `bot-sdk-adapter-appservice-web` | Spring MVC endpoints of the Application Service API, with `hs_token` authentication. |
| `bot-sdk-adapter-store-memory` | In-memory stores for processed transactions and registered users. |
| `bot-sdk-spring-boot-autoconfigure` | Configuration properties, validation, registration file export, `@MatrixEventHandler` support. |
| `bot-sdk-spring-boot-starter` | The dependency a bot declares. |
| `bot-sdk-bom` | Version alignment. |

## How an event flows

1. The homeserver sends a transaction to `PUT /_matrix/app/v1/transactions/{txnId}`.
2. The web adapter checks the `hs_token` and decodes the events with the Matrix client's JSON codec.
3. The transaction use case claims the transaction id, so that a retried transaction is ignored, and hands the events to the dispatcher. The homeserver then gets its `200` answer.
4. The dispatcher delivers each event to the matching handlers on virtual threads. Events of one room keep their order; different rooms run in parallel.
5. A handler acts as a virtual user through the messaging facade. The SDK registers the user on first use and calls the homeserver with identity assertion, retrying rate limits.

## Design principles

- **One connection for all users**: virtual users share the HTTP connection pool, and obtaining a handle for a user does no I/O.
- **Framework-free core**: the domain and the use cases are plain Java, tested without Spring. ArchUnit rules enforce it.
- **Replaceable defaults**: stores, the retry policy, query strategies and even the homeserver gateway are beans your application can override.
