# Roadmap

The SDK is built in small steps. Each step is one [OpenSpec](https://github.com/Fission-AI/OpenSpec) change, planned, reviewed and implemented on its own branch and pull request. The changes in progress are in [`openspec/changes/`](https://github.com/fherbreteau/bot-sdk-parent/tree/main/openspec/changes) of the repository.

Status values: **done**, **in progress**, **planned**.

| # | Change | Goal | Status |
|---|---|---|---|
| 0 | `add-project-documentation` | Project documentation: README, contributor guide, security policy, architecture decision records, this site. | in progress |
| 1 | `add-appservice-bot-foundation` | Multi-module hexagonal SDK and Spring Boot starter: configuration and registration file, Application Service API endpoints, virtual users, event handlers, acting as users with retries, in-memory state, sample bot. | planned |
| 2 | `add-jdbc-state-store` | JDBC adapter (Spring JDBC and Flyway; PostgreSQL and H2) for the state stores, so that processed transactions and registered users survive restarts. | planned |
| 3 | `add-e2ee-device-identity` | A device per virtual user, an Olm account through `vodozemac-java`, upload of device and one-time keys, crypto store port. | planned |
| 4 | `add-e2ee-appservice-extensions` | Reception of to-device and ephemeral events (MSC2409), and of device lists and one-time key counts (MSC3202), in transactions. | planned |
| 5 | `add-e2ee-olm-sessions` | Olm session management, and encryption and decryption of to-device messages. | planned |
| 6 | `add-e2ee-megolm-rooms` | Megolm encryption and decryption of room events, room key sharing and rotation, transparent to event handlers. | planned |
| 7 | `add-e2ee-device-tracking` | Device list tracking, key queries and one-time key claims. | planned |
| 8 | `add-observability` | Spring Boot Actuator health indicator (homeserver ping) and metrics. | planned |

The end-to-end encryption steps rely on the application-service extensions MSC2409 and MSC3202, so that one connection serves all virtual users, rather than one `/sync` loop per user. See the [compatibility](compatibility.md) page for the homeserver requirements.

The order may change as the work progresses. Each change updates this page when it starts and when it is merged.
