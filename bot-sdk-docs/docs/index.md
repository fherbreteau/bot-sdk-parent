# Matrix Bot SDK

A Spring Boot SDK for writing [Matrix](https://matrix.org/) bots that connect to a homeserver as an **application service** and act on behalf of **as many virtual users as needed**.

!!! warning "Under development"
    The SDK is at version `1.0.0-SNAPSHOT` and **no feature is implemented yet**. This site describes the planned design; every planned feature is marked as such. Follow the progress on the [roadmap](roadmap.md).

## Why this SDK?

Running a bot as a Matrix application service lets one process act for thousands of simulated users over a single connection. Every such bot has to implement the same pieces:

- the homeserver-to-bot side of the [Application Service API](https://spec.matrix.org/latest/application-service-api/): event transactions, `hs_token` checks, user and alias queries;
- the registration file;
- the bookkeeping of virtual users;
- the wiring of a Matrix client into the application.

This SDK provides them once, so that a bot only contains its own logic.

It is built on two sibling libraries:

- [`matrix-sdk-parent`](https://github.com/fherbreteau/matrix-sdk-parent), the Java Matrix client. It covers the bot-to-homeserver side, including identity assertion for virtual users.
- [`vodozemac-java`](https://github.com/fherbreteau/vodozemac-java), the Java bindings of the vodozemac cryptography library, used by the planned end-to-end encryption.

## Features

!!! warning "Planned"
    Delivered by `add-appservice-bot-foundation` — see the [roadmap](roadmap.md).

- **Spring Boot starter**: one dependency and a few configuration properties give a running application-service bot (Java 25, Spring Boot 4, virtual threads).
- **Application Service API**: transactions received exactly once per running instance, `hs_token` authentication, ping, and user and room alias queries delegated to your code.
- **Registration file**: generated from the configuration, with an export-only mode.
- **Virtual users**: any user of your namespaces is registered on first use, with no per-user connection or thread.
- **Event handlers**: plain interfaces or `@MatrixEventHandler` methods, with filters by event type, room or targeted virtual user, per-room ordering, and isolation of failures.
- **Acting as users**: send messages, replies, events and state, join, leave and invite, and set profiles as any virtual user. Rate limits and transient failures are retried for you.
- **Hexagonal architecture**: a framework-free core, with replaceable adapters for storage, homeserver access and retry policy.

Later steps add a JDBC state store, end-to-end encryption for virtual users and observability: see the [roadmap](roadmap.md).

## Where to go next

- [Installation](installation.md): requirements and dependencies.
- [Architecture](architecture.md): how the SDK is organized.
- [User guide](guide/index.md): how to write a bot.
- [Compatibility](compatibility.md): supported Java, Spring Boot and homeserver versions.
- [API reference](api.md): Javadoc.
