# Virtual users and event targeting

Status: **accepted**, not implemented. Decided in [`add-appservice-bot-foundation`](../../openspec/changes/add-appservice-bot-foundation/design.md), decisions D6 and D7.

## Context

A bot built with the SDK simulates as many users as it needs, inside the user namespaces of its registration. The users must exist on the homeserver before they act, but registering them all upfront is not practical. Handlers also need to know which of their virtual users an event concerns.

## Decision

**Identification.**
- A user id is a virtual user if and only if its server name is the configured server name and the full id matches a configured user namespace regex. The regexes are compiled once.
- The sender user, built from `sender_localpart`, is the bot's main user and is recognized separately.
- Localparts are validated against the grammar of the specification and the namespaces before any request is sent.

**On-demand registration.**
- Before the first action of a virtual user, the SDK registers it with the `m.login.application_service` registration type.
- Concurrent first actions share one in-flight registration (a `ConcurrentHashMap<UserId, CompletableFuture<Void>>`).
- `VirtualUserRegistry` remembers registered users, so later actions send no registration request.
- `M_USER_IN_USE` counts as success, which makes registration tolerant of restarts and of the in-memory store.
- The sender user is never registered.

**Handles without I/O.** Acting as a user goes through `matrix-sdk-parent`'s `ApplicationService.client(userId)`. It performs no request and shares one connection pool for all users.

**Targeting.** The targets of an event are the virtual users found in:
- the `state_key` of an `m.room.member` event;
- `content["m.mentions"].user_ids`.

The flags "sent by a virtual user" and "sent by the sender user" let the dispatcher skip the bot's own events by default, which prevents echo loops.

## Alternatives

- **Register every user at startup or explicitly only**: rejected as the only option. It does not scale to thousands of users. Explicit provisioning, with an optional profile, remains available.
- **Targeting from room membership**: rejected for now. It needs a room state cache, which the SDK does not keep. A future room-state module can add it.

## Consequences

- The first action of a new user costs one extra request.
- Targeting only covers membership events and explicit mentions. A message in a room where virtual users are members, but that mentions none of them, has no targets.

## Sources

- [Application Service API: server admin style permissions](https://spec.matrix.org/latest/application-service-api/#server-admin-style-permissions)
- [User identifiers](https://spec.matrix.org/latest/appendices/#user-identifiers)
- [User and room mentions](https://spec.matrix.org/latest/client-server-api/#user-and-room-mentions)
