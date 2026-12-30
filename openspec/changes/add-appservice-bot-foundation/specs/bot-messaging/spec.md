# Spec Delta

## Purpose

Defines the outbound actions bot code performs on behalf of a virtual user or of the bot's main user: sending messages and events, managing room membership and profile, with consistent error and rate-limit handling.

## ADDED Requirements

### Requirement: Acting as a user
The SDK SHALL let bot code select an acting identity (a virtual user or the bot's main user) and perform actions with it. Selecting a user that is neither SHALL fail without any request being sent.

#### Scenario: Acting as a non-virtual user
- **WHEN** bot code tries to act as `@someone:example.org` outside the namespaces
- **THEN** the SDK raises an error and sends no request

### Requirement: Sending messages and events
The acting identity SHALL be able to send a text message, a notice, a reply to an event, an arbitrary room event with a given type and content, and a state event, receiving the resulting event id.

#### Scenario: Send text
- **WHEN** bot code sends the text `hello` as `@sim_alice:example.org` in room R
- **THEN** the room receives an `m.room.message` with `msgtype` `m.text` and body `hello` from `@sim_alice:example.org`, and the event id is returned

#### Scenario: Reply
- **WHEN** bot code replies to event E with text `ok`
- **THEN** the sent message references E as the event it replies to

### Requirement: Timestamp massaging
When sending a room event or state event, bot code SHALL be able to supply an origin timestamp, which the SDK forwards using the application-service timestamp parameter.

#### Scenario: Backdated message
- **WHEN** bot code sends a message with a timestamp of yesterday
- **THEN** the event's origin timestamp equals the supplied timestamp

### Requirement: Membership and profile actions
The acting identity SHALL be able to join a room by id or alias, leave a room, invite a user to a room, and set its display name and avatar URL.

#### Scenario: Accepting an invite
- **WHEN** a handler receives an invite for a virtual user and joins the room as that user
- **THEN** the virtual user becomes a member of the room

### Requirement: Registration before acting
Every action performed as a virtual user SHALL be preceded, when needed, by the on-demand registration defined for virtual users.

#### Scenario: Join as new user
- **WHEN** bot code joins a room as a never-used virtual user
- **THEN** the user is registered and then joins

### Requirement: Rate-limit handling
For every call the SDK makes to the homeserver, including on-demand registration and provisioning, the SDK SHALL retry a call answered with errcode `M_LIMIT_EXCEEDED`, up to a configurable number of attempts, before raising an error. It SHALL wait at least the delay advertised by the homeserver, even when that delay exceeds the configured maximum delay, or a configurable default when none is advertised. Bot code SHALL NOT have to implement any retry.

#### Scenario: Temporary rate limit
- **WHEN** a send is rate limited once with a retry delay of 200 ms
- **THEN** the SDK retries after at least 200 ms and returns the event id of the successful retry, without the bot code seeing the rate limit

#### Scenario: Advertised delay above the maximum delay
- **WHEN** the maximum delay is 30 s and a send is rate limited with an advertised retry delay of 45 s
- **THEN** the SDK waits at least 45 s before retrying

#### Scenario: Persistent rate limit
- **WHEN** every attempt is rate limited
- **THEN** the SDK raises a rate-limit error after the configured number of attempts

#### Scenario: Rate-limited registration
- **WHEN** the on-demand registration of a virtual user is rate limited once
- **THEN** the registration is retried and the action that triggered it completes

### Requirement: Transient failure handling
The SDK SHALL retry idempotent homeserver calls (event sends, state events and profile updates) that fail with a network error, a timeout, or HTTP `502`, `503` or `504`, within the same attempt limit. It SHALL NOT retry non-idempotent calls (registration, join, leave, invite) on such failures.

#### Scenario: Gateway timeout on send
- **WHEN** a send fails once with HTTP `504` and then succeeds
- **THEN** the SDK returns the event id and the event appears exactly once in the room

#### Scenario: Network error on join
- **WHEN** a join fails with a network error
- **THEN** the SDK raises the error without retrying

### Requirement: Replaceable retry strategy
The retry behavior SHALL come from a default strategy that the application MAY replace with its own implementation or disable through configuration. When replaced, the SDK SHALL use only the application's strategy.

#### Scenario: Custom strategy
- **WHEN** the application declares its own retry strategy
- **THEN** the SDK uses it for every homeserver call and does not create the default strategy

#### Scenario: Retries disabled
- **WHEN** retries are disabled in the configuration and a call is rate limited
- **THEN** the SDK raises the rate-limit error after the first attempt

### Requirement: Error reporting
Homeserver errors SHALL be surfaced to bot code as SDK exceptions carrying the HTTP status, the Matrix errcode and error message, without exposing tokens.

#### Scenario: Forbidden send
- **WHEN** a virtual user sends to a room it is not a member of
- **THEN** bot code receives an exception with errcode `M_FORBIDDEN`
