# Matrix Bot SDK

[![GitHub Pages](https://github.com/fherbreteau/bot-sdk-parent/actions/workflows/pages.yml/badge.svg)](https://github.com/fherbreteau/bot-sdk-parent/actions/workflows/pages.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

A Spring Boot SDK for writing [Matrix](https://spec.matrix.org/) bots that connect to a homeserver as an **application service** and act on behalf of **as many virtual users as needed**.

> Status: **under development** (`1.0.0-SNAPSHOT`). No feature is implemented yet: the first one is planned in [`add-appservice-bot-foundation`](openspec/changes/add-appservice-bot-foundation/proposal.md). See the [roadmap](bot-sdk-docs/docs/roadmap.md).

User documentation: <https://fherbreteau.github.io/bot-sdk-parent/> (sources in [`bot-sdk-docs`](bot-sdk-docs/README.md)).

## Why this SDK?

An application service lets one process act for thousands of simulated users over a single connection. Every such bot needs the same pieces:
- the homeserver-to-bot side of the Application Service API;
- a registration file;
- virtual-user bookkeeping;
- the wiring of a Matrix client.

This SDK provides them once. All of the following is planned:

- **Spring Boot starter**: Java 25, Spring Boot 4, Spring MVC on virtual threads.
- **Application Service API**: transactions handled once per running instance, `hs_token` authentication, ping, and user and room alias queries delegated to the bot.
- **Registration file**: generated from the configuration.
- **Virtual users**: registered on first use, sharing one connection pool, with no per-user thread.
- **Event handlers**: plain interfaces or `@MatrixEventHandler` methods, with filters, per-room ordering and failure isolation.
- **Acting as any virtual user**: messages, events, state, membership and profiles, with rate limits and transient failures retried by a replaceable policy.
- **Hexagonal architecture**: a framework-free core with replaceable adapters.
- **Later steps**: a JDBC state store, end-to-end encryption for virtual users through `vodozemac-java` and the application-service extensions, and observability.

It builds on two sibling projects:
- [`matrix-sdk-parent`](https://github.com/fherbreteau/matrix-sdk-parent), the Java Matrix client;
- [`vodozemac-java`](https://github.com/fherbreteau/vodozemac-java), the Java bindings of the vodozemac cryptography library.

## Architecture

Planned modules (see [`docs/architecture/hexagonal-module-layout.md`](docs/architecture/hexagonal-module-layout.md)):

```text
bot-sdk-parent
├── bot-sdk-domain                     Domain: virtual users, events, targeting (on top of matrix-model)
├── bot-sdk-application                Use cases, ports, bot SPI — framework-free
├── bot-sdk-adapter-matrix-client      Homeserver calls through matrix-sdk-parent, retry policy
├── bot-sdk-adapter-appservice-web     Application Service API endpoints (Spring MVC)
├── bot-sdk-adapter-store-memory       In-memory state stores
├── bot-sdk-spring-boot-autoconfigure  Properties, registration file, @MatrixEventHandler, wiring
├── bot-sdk-spring-boot-starter        The dependency a bot declares
├── bot-sdk-bom                        Version alignment
├── bot-sdk-sample                     Sample bot (not published)
├── bot-sdk-integration-tests          Synapse and architecture tests (not published)
└── bot-sdk-docs                       User documentation site (MkDocs, not a Maven module)
```

## Requirements

- Java 25 or later
- Spring Boot 4.x
- A homeserver implementing the Application Service API: see [Compatibility](bot-sdk-docs/docs/compatibility.md) and [`docs/synapse-compatibility.md`](docs/synapse-compatibility.md)

## Documentation

| For | Where |
|---|---|
| Bot developers | [User documentation site](https://fherbreteau.github.io/bot-sdk-parent/), with sources in [`bot-sdk-docs/`](bot-sdk-docs/README.md) |
| Maintainers | [`docs/`](docs/README.md): architecture decision records, CI and release, Synapse compatibility |
| Contributors | [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) |
| AI agents | [`AGENTS.md`](AGENTS.md) |
| Planning | [`openspec/`](openspec/): changes in progress and specifications |
| History | [`CHANGELOG.md`](CHANGELOG.md) |

## Security

Please report vulnerabilities privately, as described in [`SECURITY.md`](SECURITY.md). It also lists the security responsibilities of a bot operator.

## License

[Apache License 2.0](LICENSE).
