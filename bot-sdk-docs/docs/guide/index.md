# User guide

!!! warning "Planned"
    The guide pages are written by the change that implements each feature. The first ones come with `add-appservice-bot-foundation` — see the [roadmap](../roadmap.md).

The guide will explain how to write a bot with the SDK, one topic per page:

| Topic | Content | Delivered by |
|---|---|---|
| Configuration | Application-service properties, validation, registration file export, retry settings. | `add-appservice-bot-foundation` |
| Event handlers | Handler interface and `@MatrixEventHandler` methods, filters, per-room ordering, own events, error isolation. | `add-appservice-bot-foundation` |
| Acting as users | Sending messages and events, membership, profiles, timestamps, error handling. | `add-appservice-bot-foundation` |
| Homeserver queries | Creating users and rooms on demand when the homeserver asks about them. | `add-appservice-bot-foundation` |
| Persistent state | JDBC state store. | `add-jdbc-state-store` |
| End-to-end encryption | Encrypted rooms for virtual users. | E2EE changes |

Until then, the [architecture](../architecture.md) page gives an overview of how a bot built with the SDK works.
