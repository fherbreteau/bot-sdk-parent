# Spec Delta

## Purpose

Lets the homeserver ask the bot whether a user or room alias inside its namespaces exists, and lets bot code decide, so that virtual users and rooms can be created lazily when first referenced.

## ADDED Requirements

### Requirement: User query
The SDK SHALL answer authenticated `GET /_matrix/app/v1/users/{userId}`. For a user outside the configured user namespaces it SHALL respond `404` with errcode `M_NOT_FOUND` without consulting the bot. For a user inside the namespaces it SHALL consult the bot's user query strategy.

#### Scenario: User outside namespaces
- **WHEN** the homeserver queries a user id that matches no user namespace
- **THEN** the SDK responds `404` `M_NOT_FOUND` and the strategy is not called

#### Scenario: Strategy accepts the user
- **WHEN** the strategy decides that a queried user in the namespace should exist
- **THEN** the SDK registers that virtual user (applying the optional profile returned by the strategy) and responds `200 {}`

#### Scenario: Strategy declines the user
- **WHEN** the strategy decides that a queried user should not exist
- **THEN** the SDK responds `404` `M_NOT_FOUND`

### Requirement: Room alias query
The SDK SHALL answer authenticated `GET /_matrix/app/v1/rooms/{roomAlias}`. For an alias outside the configured alias namespaces it SHALL respond `404` `M_NOT_FOUND` without consulting the bot. For an alias inside the namespaces it SHALL consult the bot's alias query strategy, which is responsible for creating the room with that alias.

#### Scenario: Strategy creates the room
- **WHEN** the strategy reports that it created a room for the queried alias
- **THEN** the SDK responds `200 {}`

#### Scenario: Alias outside namespaces
- **WHEN** the homeserver queries an alias matching no alias namespace
- **THEN** the SDK responds `404` `M_NOT_FOUND`

### Requirement: Safe defaults
When the bot provides no strategy, the SDK SHALL decline every user and alias query with `404` `M_NOT_FOUND`.

#### Scenario: No strategy configured
- **WHEN** the homeserver queries a user inside the namespace and the bot declares no user query strategy
- **THEN** the SDK responds `404` `M_NOT_FOUND`

### Requirement: Strategy failures
If a strategy throws or the registration it triggers fails, the SDK SHALL log the error without secrets and respond `404` `M_NOT_FOUND`.

#### Scenario: Strategy throws
- **WHEN** the user query strategy throws an exception
- **THEN** the SDK responds `404` `M_NOT_FOUND` and the error is logged
