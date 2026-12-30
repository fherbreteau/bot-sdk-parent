# Maintainer documentation

Documentation for the people who build and maintain the SDK. User documentation lives in the [site sources](../bot-sdk-docs/README.md), published at <https://fherbreteau.github.io/bot-sdk-parent/>.

## Architecture decision records

Each record states its status: `proposed`, `accepted`, `implemented` or `superseded by …`. A change that implements a decision moves it to `implemented`. A change that alters a decision updates the record, or supersedes it with a new one.

| Record | Status |
|---|---|
| [Hexagonal module layout](architecture/hexagonal-module-layout.md) | accepted |
| [Transaction delivery and event dispatch](architecture/transaction-delivery.md) | accepted |
| [Application Service HTTP API](architecture/appservice-http-api.md) | accepted |
| [Virtual users and event targeting](architecture/virtual-users.md) | accepted |
| [Retry of homeserver calls](architecture/homeserver-retry.md) | accepted |
| [Configuration and registration file](architecture/configuration-and-registration.md) | accepted |
| [Event handlers and `@MatrixEventHandler`](architecture/event-handler-annotation.md) | accepted |
| [End-to-end encryption through application-service extensions](architecture/e2ee-through-appservice-extensions.md) | accepted (direction only) |

## Other documents

- [Continuous integration and release](ci-and-release.md): workflows, release procedure and one-time setup.
- [Synapse compatibility](synapse-compatibility.md): homeserver features and settings the SDK relies on, and their test status.

## Planning

Changes are planned with [OpenSpec](https://github.com/Fission-AI/OpenSpec) in [`openspec/`](../openspec/):
- the changes in progress are in `openspec/changes/`;
- the specifications of the delivered behavior are in `openspec/specs/`.
