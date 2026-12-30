# Spec Delta

## Purpose

Defines how events received from the homeserver reach bot code: the handler contract (plain interface and annotated methods), the information handlers receive, filtering, ordering, concurrency and failure isolation.

## ADDED Requirements

### Requirement: Handler contract
The SDK SHALL dispatch every received event to all registered handlers whose filters match. Handlers SHALL be registrable either by implementing the SDK's handler interface or by annotating methods of application components; both forms SHALL receive the same information and obey the same rules.

#### Scenario: Interface handler
- **WHEN** the application declares a component implementing the handler interface and an event arrives
- **THEN** the handler is invoked with that event

#### Scenario: Annotated handler
- **WHEN** the application declares a component with a method annotated as a Matrix event handler and an event arrives
- **THEN** the method is invoked with that event

### Requirement: Event context
Each handler invocation SHALL receive the event (type, id, room id, sender, origin timestamp, state key when present, typed content or raw content for unknown types) and a context exposing the virtual users targeted by the event, whether the sender is a virtual user or the bot's main user, and the outbound messaging facade.

#### Scenario: Membership event targeting a virtual user
- **WHEN** a user invites `@sim_alice:example.org` to a room
- **THEN** the context lists `@sim_alice:example.org` as targeted

#### Scenario: Message mentioning virtual users
- **WHEN** a message's `m.mentions.user_ids` contains two virtual users and one regular user
- **THEN** the context lists exactly the two virtual users as targeted

### Requirement: Annotated method signatures
Annotated handler methods SHALL accept any combination of the event and the context as parameters. A method with an unsupported parameter SHALL make the application fail at startup with a message naming the method.

#### Scenario: Unsupported parameter
- **WHEN** an annotated method declares a parameter of an unsupported type
- **THEN** startup fails naming the class, the method and the parameter

### Requirement: Handler filters
Handlers SHALL be able to restrict the events they receive by event type, by room id, and to events that target at least one virtual user. A handler without filters SHALL receive all events.

#### Scenario: Type filter
- **WHEN** a handler is restricted to `m.room.message` and an `m.room.member` event arrives
- **THEN** the handler is not invoked

#### Scenario: Targeted filter
- **WHEN** a handler is restricted to targeted events and a message mentions no virtual user
- **THEN** the handler is not invoked

### Requirement: Own events are skipped by default
Events whose sender is a virtual user or the bot's main user SHALL NOT be delivered to a handler unless that handler explicitly opts in.

#### Scenario: Echo prevention
- **WHEN** a virtual user's own message comes back in a transaction
- **THEN** handlers that did not opt in are not invoked

### Requirement: Ordering and concurrency
Events of the same room SHALL be delivered to handlers in the order they appear in transactions; events of different rooms SHALL be processed concurrently. Handler code SHALL run on virtual threads.

#### Scenario: Same-room order
- **WHEN** a transaction contains events A then B for room R
- **THEN** every handler finishes processing A before receiving B

#### Scenario: Cross-room concurrency
- **WHEN** a handler blocks on an event of room R1
- **THEN** events of room R2 are still delivered

### Requirement: Failure isolation
An exception thrown by a handler SHALL be logged with the event id and handler name and SHALL NOT prevent other handlers or later events from being processed.

#### Scenario: One handler fails
- **WHEN** handler H1 throws on an event and handler H2 also matches it
- **THEN** H2 is still invoked and the next events are still delivered

### Requirement: Graceful shutdown
On application shutdown the SDK SHALL stop accepting transactions and SHALL wait for in-flight handler invocations up to a configurable timeout.

#### Scenario: Shutdown during processing
- **WHEN** the application stops while a handler is running
- **THEN** the handler is allowed to finish within the timeout before the process exits
