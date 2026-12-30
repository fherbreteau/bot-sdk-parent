# End-to-end encryption through application-service extensions

Status: **accepted** (direction only). Decided while planning [`add-appservice-bot-foundation`](../../openspec/changes/add-appservice-bot-foundation/proposal.md) (roadmap); the detailed design comes with the end-to-end encryption changes of the [roadmap](../../bot-sdk-docs/docs/roadmap.md).

## Context

Virtual users must be able to take part in encrypted rooms. Each encrypting user needs:
- a device;
- Olm and Megolm sessions, built with [`vodozemac-java`](https://github.com/fherbreteau/vodozemac-java);
- its to-device messages, such as room keys;
- device-list changes.

A regular client receives these through `/sync`. An application service only receives room events in its transactions.

## Decision

Encrypted traffic for virtual users is received through the **application-service extensions**, so that one connection serves all virtual users:
- **MSC2409**: to-device messages and ephemeral events for the users of the namespaces, pushed in transactions.
- **MSC3202**: device-list changes and one-time key counts pushed in transactions, and device masquerading.

Virtual-user devices use the `device_id` identity assertion and the application-service device management of the specification (v1.17). The work is split into the roadmap changes:
- `add-e2ee-device-identity`
- `add-e2ee-appservice-extensions`
- `add-e2ee-olm-sessions`
- `add-e2ee-megolm-rooms`
- `add-e2ee-device-tracking`

## Alternatives

- **One `/sync` loop per encrypting virtual user**: rejected. It works on any homeserver, but it costs one long-polling connection and one sync state per user, which does not scale to many users.

## Consequences

- The homeserver must support and enable MSC2409 and MSC3202. They are experimental in Synapse; the settings are listed in [`docs/synapse-compatibility.md`](../synapse-compatibility.md).
- The bot SDK implements the Matrix crypto layer itself (key upload payloads, session management, room key sharing, crypto store) on top of the primitives of `vodozemac-java`, which provides none of it.

## Sources

- [MSC2409: Proposal to send typing, presence and receipts to appservices](https://github.com/matrix-org/matrix-spec-proposals/pull/2409)
- [MSC3202: Encrypted appservices](https://github.com/matrix-org/matrix-spec-proposals/pull/3202)
- [Application Service API: identity assertion](https://spec.matrix.org/latest/application-service-api/#identity-assertion)
