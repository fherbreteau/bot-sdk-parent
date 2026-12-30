# Spec Delta

## Purpose

Defines the simulated users the bot controls: which user ids it may act as, how they are created on the homeserver, and how bot code obtains a handle to act as any number of them concurrently.

## ADDED Requirements

### Requirement: Virtual user identification
The SDK SHALL consider a user id a virtual user if and only if its server name equals the configured server name and its full id matches at least one configured user namespace regex. The sender user (built from the sender localpart) SHALL be recognized separately as the bot's main user.

#### Scenario: Matching user
- **WHEN** the user namespace is `@sim_.*:example.org` and the user id is `@sim_alice:example.org`
- **THEN** the user is a virtual user

#### Scenario: Other server
- **WHEN** the user id is `@sim_alice:other.org`
- **THEN** the user is not a virtual user

### Requirement: Virtual user ids from localparts
The SDK SHALL build virtual user ids from a localpart and SHALL reject a localpart that is not valid or whose resulting id falls outside the user namespaces, without calling the homeserver.

#### Scenario: Localpart outside namespace
- **WHEN** bot code asks for the virtual user `bob` and the namespace is `@sim_.*:example.org`
- **THEN** the SDK raises an error stating that the user is outside the namespaces and no request is sent

### Requirement: On-demand registration
Before the first action performed as a virtual user, the SDK SHALL register that user on the homeserver with the application-service registration type, and SHALL remember that the user is registered so that later actions send no further registration request.

#### Scenario: First action
- **WHEN** bot code sends a message as a virtual user never registered before
- **THEN** the SDK registers the user, then sends the message

#### Scenario: Later actions
- **WHEN** bot code sends a second message as the same virtual user
- **THEN** no registration request is sent

#### Scenario: User already exists on the homeserver
- **WHEN** registration fails with errcode `M_USER_IN_USE`
- **THEN** the SDK treats the user as registered and performs the action

### Requirement: Concurrent registration
Concurrent first actions for the same virtual user SHALL result in at most one registration request.

#### Scenario: Two handlers act as a new user at once
- **WHEN** two threads act simultaneously as a virtual user not yet registered
- **THEN** exactly one registration request is sent and both actions complete

### Requirement: Scalable virtual user handles
Obtaining a handle to act as a virtual user SHALL perform no network I/O, and the SDK SHALL support thousands of distinct virtual users sharing one connection pool to the homeserver.

#### Scenario: Many virtual users
- **WHEN** bot code obtains handles for 10 000 distinct virtual users
- **THEN** no request is sent until an action is performed and all handles share the same HTTP connection pool

### Requirement: Explicit provisioning
The SDK SHALL let bot code register a virtual user explicitly, with an optional display name and avatar URL, ahead of any action.

#### Scenario: Provision with profile
- **WHEN** bot code provisions `sim_alice` with display name `Alice`
- **THEN** the user is registered if needed and its display name is set to `Alice`
