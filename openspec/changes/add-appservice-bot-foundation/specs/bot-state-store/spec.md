# Spec Delta

## Purpose

Defines the state the SDK keeps between requests (processed transactions, registered virtual users), the replaceable storage contract behind it, and the in-memory default implementation.

## ADDED Requirements

### Requirement: Replaceable storage
The SDK SHALL access its state only through storage contracts for processed transaction ids and registered virtual users. When the application provides its own implementation of a contract, the SDK SHALL use it instead of the default.

#### Scenario: Custom store
- **WHEN** the application declares its own processed-transaction store
- **THEN** the SDK records and checks transaction ids through it and does not create the default store

### Requirement: In-memory default
When no other implementation is provided, the SDK SHALL use in-memory stores, and SHALL log at startup that state will not survive a restart.

#### Scenario: Default configuration
- **WHEN** the application starts without any store implementation
- **THEN** in-memory stores are used and a startup warning states that state is not persistent

### Requirement: Bounded transaction history
The in-memory processed-transaction store SHALL keep at most a configurable number of most recent transaction ids, evicting the oldest first.

#### Scenario: Capacity reached
- **WHEN** the capacity is 3 and transactions t1, t2, t3, t4 are recorded
- **THEN** t1 is no longer known and t2, t3, t4 are

### Requirement: Atomic transaction claim
Recording a transaction id SHALL be atomic: when two callers try to claim the same id, exactly one SHALL succeed.

#### Scenario: Concurrent claims
- **WHEN** two threads claim transaction id `t1` at the same time
- **THEN** exactly one claim succeeds

### Requirement: Restart tolerance
Losing the in-memory state SHALL NOT break the bot: virtual users already registered on the homeserver SHALL be treated as registered on their next action.

#### Scenario: Restart
- **WHEN** the bot restarts and acts as a virtual user registered before the restart
- **THEN** the action succeeds after the registration attempt reports the user already exists
