# Application Service HTTP API

Status: **accepted**, not implemented. Decided in [`add-appservice-bot-foundation`](../../openspec/changes/add-appservice-bot-foundation/design.md), decision D5.

## Context

`matrix-sdk-parent` deliberately leaves the homeserver-to-application-service side of the protocol to its users, so the bot SDK has to serve it. The endpoints must authenticate the homeserver, decode events exactly like the client side does, and must not interfere with the bot's own HTTP endpoints or its JSON configuration.

## Decision

- **Endpoints**, in `bot-sdk-adapter-appservice-web` (Spring MVC):
  - `PUT /_matrix/app/v1/transactions/{txnId}`
  - `POST /_matrix/app/v1/ping`
  - `GET /_matrix/app/v1/users/{userId}`
  - `GET /_matrix/app/v1/rooms/{roomAlias}`
  - A catch-all on `/_matrix/app/v1/**`, including the third-party lookups, answers `404 M_UNRECOGNIZED`.
- **Authentication**: a `HandlerInterceptor` registered on `/_matrix/app/**` only reads `Authorization: Bearer <hs_token>`. It compares tokens in constant time (`MessageDigest.isEqual` on UTF-8 bytes) and answers `401 M_UNAUTHORIZED` when the header is missing or `403 M_FORBIDDEN` when the token is wrong.
- **Decoding**: request bodies are read as bytes and decoded with the `JsonCodec` of `matrix-sdk-parent`, not with Spring's message converters. Event types, typed contents and unknown events are therefore handled exactly as on the client side. A malformed body gets `400 M_BAD_JSON`.
- **Errors**: they use the Matrix format `{"errcode": "...", "error": "..."}`.
- **Out of scope**: the legacy unprefixed paths (`/transactions/{txnId}`) and the `access_token` query parameter. Both are deprecated by the specification and no longer used by current Synapse.

## Alternatives

- **Spring message converters (Jackson) for the bodies**: rejected. They would duplicate the event decoding of `matrix-sdk-parent`, and the bot's own Jackson configuration could change how Matrix events are read.
- **Spring Security for the token check**: rejected. It is a heavy dependency for a single bearer-token comparison, and it would impose security configuration on every bot.
- **Supporting the legacy paths and query-parameter token**: rejected. They are deprecated, and the query parameter exposes the token in access logs.

## Consequences

- The bot's own endpoints and JSON settings are untouched.
- The homeserver must reach the bot over HTTP. Operators restrict this endpoint to the homeserver (see [`SECURITY.md`](../../SECURITY.md)).

## Sources

- [Application Service API](https://spec.matrix.org/latest/application-service-api/)
