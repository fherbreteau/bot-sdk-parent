# Hexagonal module layout

Status: **accepted**, not implemented. Decided in [`add-appservice-bot-foundation`](../../openspec/changes/add-appservice-bot-foundation/design.md), decisions D1, D2 and D12.

## Context

The SDK must let bots act for many virtual users over the Matrix Application Service API, on top of the Matrix client [`matrix-sdk-parent`](https://github.com/fherbreteau/matrix-sdk-parent) and Spring Boot. Bot logic (virtual users, event routing, actions) must stay testable without Spring or a homeserver. Technical choices must also stay replaceable: the storage, the HTTP stack, the Matrix client and the retry policy.

## Decision

The project is a Maven multi-module build organized as ports and adapters. The base package is `io.github.fherbreteau.matrix_bot`.

| Module | Layer | Depends on |
|---|---|---|
| `bot-sdk-domain` | Domain: namespaces and `VirtualUserPolicy`, `BotEvent`, targeting rules, domain exceptions | `matrix-model` |
| `bot-sdk-application` | Use cases, inbound and outbound ports, bot SPI | domain |
| `bot-sdk-adapter-matrix-client` | Outbound: `HomeserverGateway` on top of `ApplicationService`, retry policy | application, `matrix-core`, `matrix-http-jdk`, `matrix-json-jackson3` |
| `bot-sdk-adapter-appservice-web` | Inbound: Spring MVC endpoints of `/_matrix/app/v1/` | application, `spring-webmvc`, `matrix-core` (`JsonCodec` only) |
| `bot-sdk-adapter-store-memory` | Outbound: in-memory stores | application |
| `bot-sdk-spring-boot-autoconfigure` | Properties, validation, registration export, `@MatrixEventHandler`, wiring | adapters (optional), Spring Boot |
| `bot-sdk-spring-boot-starter` | Dependency aggregate | autoconfigure and adapters |
| `bot-sdk-bom` | Version alignment, including the `matrix-*` modules and `vodozemac-java` | — |
| `bot-sdk-sample`, `bot-sdk-integration-tests` | Sample bot; Synapse and ArchUnit tests (not published) | starter |

Ports:

- **Inbound**: `ReceiveTransactionUseCase`, `UserQueryUseCase`, `RoomAliasQueryUseCase`, `VirtualUsers`, `BotActions`.
- **Outbound**: `HomeserverGateway`, `ProcessedTransactionStore`, `VirtualUserRegistry`.
- **Bot SPI**: `MatrixEventHandler`, `UserQueryStrategy` and `RoomAliasQueryStrategy`. The query strategies decline by default.

The gateway throws domain exceptions. The application layer never sees `matrix-core` types.

**`matrix-model` is a shared kernel.** The domain uses its identifiers and event records directly. They are dependency-free records that describe the protocol.

Dependency rules, enforced by ArchUnit in `bot-sdk-integration-tests`:
- the domain and the application never depend on Spring, servlet APIs or `matrix_client.core`;
- adapters never depend on each other;
- the domain does not depend on the application.

The Spring Boot BOM is imported in `dependencyManagement` instead of using `spring-boot-starter-parent` as parent.

## Alternatives

- **Own event model in the domain**: rejected. Every event type would have to be mapped, typed content would be lost, and two models would drift apart.
- **Single `core` module for domain and application**: rejected. Two modules make the "no use case in the domain" rule checkable at little cost.
- **`spring-boot-starter-parent` as parent**: rejected. It would leak Spring's plugin configuration into the SDK parent and BOM.

## Consequences

- The domain and the use cases are tested with plain JUnit and hand-written fakes.
- Any adapter can be replaced by declaring a bean of its port type.
- A change of `matrix-model` can affect the domain. This is accepted, because both projects have the same maintainer and `matrix-model` follows the Matrix specification.

## Sources

- [Hexagonal architecture (Alistair Cockburn)](https://alistair.cockburn.us/hexagonal-architecture/)
- `matrix-sdk-parent` [application service mode](https://github.com/fherbreteau/matrix-sdk-parent/blob/main/docs/architecture/application-service-mode.md)
