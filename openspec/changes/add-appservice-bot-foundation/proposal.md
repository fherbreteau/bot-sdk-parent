# Proposal

## Why

Building a Matrix bot that drives many virtual users means repeating, in every project, the homeserver-to-application-service side of the protocol (transactions, `hs_token` checks, user/alias queries, registration file), the bookkeeping of virtual users, and the wiring of a Matrix client into Spring. `matrix-sdk-parent` deliberately covers only the application-service-to-homeserver side (see its `docs/architecture/application-service-mode.md`), so a reusable bot SDK on top of it is needed. This change lays the foundation: a hexagonal, multi-module Spring Boot SDK that connects to a homeserver as an application service, receives events, and lets bot code react on behalf of any number of simulated users. End-to-end encryption and persistent storage are delivered by later, separate changes listed in the roadmap below.

## What Changes

- Create the `bot-sdk-parent` Maven multi-module project (Java 25, Spring Boot 4, Spring MVC on virtual threads), organized as a hexagonal architecture: domain, application (use cases and ports), adapters, Spring Boot auto-configuration, starter, BOM, sample bot and integration tests.
- Set up quality gates and delivery: Maven wrapper, formatting check, JaCoCo coverage gate, GitHub Actions CI, snapshots on GitHub Packages, releases on Maven Central under `io.github.fherbreteau`, Apache-2.0 license. Consume `matrix-sdk-parent` `1.0.0-SNAPSHOT` from GitHub Packages until its first release.
- Bind the application-service configuration (homeserver URL, `as_token`, `hs_token`, sender localpart, user and alias namespaces) with validation, and generate the matching registration YAML for the homeserver.
- Serve the homeserver-to-AS API: `PUT /_matrix/app/v1/transactions/{txnId}` with `hs_token` authentication and idempotent processing, plus `POST /_matrix/app/v1/ping`.
- Answer `GET /_matrix/app/v1/users/{userId}` and `GET /_matrix/app/v1/rooms/{roomAlias}` by delegating to bot-provided strategies, with safe defaults.
- Manage virtual users: namespace checks, on-demand registration (once per user), and a per-user Matrix client obtained without I/O.
- Dispatch incoming events to bot code through a plain-Java inbound port and through `@MatrixEventHandler` annotated Spring bean methods, with filters (event type, room, targeted virtual user), concurrent execution on virtual threads and per-handler error isolation.
- Provide an outbound messaging facade to act as a virtual user: send text/notice/custom events and state, join/leave/invite. Rate limits and transient failures of homeserver calls are retried transparently by the Matrix client adapter, using a default strategy that the bot can replace or disable.
- Define storage ports (processed transactions, registered virtual users) with an in-memory adapter.
- Provide a sample echo bot, and write the user guide pages of these features into the documentation site created by `add-project-documentation` (which must be merged first), updating its roadmap and architecture decision records.

Roadmap (out of scope here, one OpenSpec change each, in this order):
1. `add-jdbc-state-store`: JDBC adapter (Spring JDBC + Flyway, PostgreSQL and H2) for the storage ports.
2. `add-e2ee-device-identity`: per-virtual-user devices (`PUT /devices`, `device_id` assertion), Olm account via `vodozemac-java`, device/one-time key upload, crypto store port.
3. `add-e2ee-appservice-extensions`: MSC2409 (to-device and ephemeral events in transactions) and MSC3202 (device lists, OTK counts) reception.
4. `add-e2ee-olm-sessions`: Olm session management and to-device encryption/decryption.
5. `add-e2ee-megolm-rooms`: Megolm room encryption/decryption, room key sharing and rotation, transparent to event handlers.
6. `add-e2ee-device-tracking`: device list tracking and key query/claim.
7. `add-observability`: Actuator health indicator (homeserver ping), metrics.

## Capabilities

### New Capabilities

- `build-and-release`: module layout and dependency rules of the hexagonal architecture, toolchain, quality gates, CI and artifact publication.
- `appservice-configuration`: application-service configuration properties, their validation, and registration YAML generation.
- `appservice-transactions`: reception of homeserver transactions and pings, `hs_token` authentication, idempotency and error responses.
- `appservice-queries`: homeserver user and room alias existence queries and their delegation to the bot.
- `virtual-users`: namespace membership, registration and per-user client access for simulated users.
- `event-handling`: dispatching received events to bot handlers (port and annotations), filtering, concurrency and error isolation.
- `bot-messaging`: outbound actions performed on behalf of a virtual user.
- `bot-state-store`: storage ports for SDK state and their in-memory implementation.

### Modified Capabilities

None (greenfield project).

## Impact

- New repository content only (`github.com/fherbreteau/bot-sdk-parent`); no existing code is affected.
- Dependencies: `io.github.fherbreteau:matrix-core`, `matrix-model`, `matrix-json-jackson3`, `matrix-http-jdk` (`1.0.0-SNAPSHOT`, GitHub Packages, requires a read token in CI and locally); Spring Boot 4.x; Testcontainers with Synapse for integration tests. `vodozemac-java` is only managed in the BOM here and used from the E2EE changes on.
- Exposes an HTTP endpoint that the homeserver must reach; deployments need network access from the homeserver to the bot.
