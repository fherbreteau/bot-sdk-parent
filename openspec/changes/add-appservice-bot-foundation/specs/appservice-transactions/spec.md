# Spec Delta

## Purpose

Covers the homeserver-to-application-service push API: authenticating the homeserver, accepting event transactions exactly once, and answering pings, as defined by the Matrix Application Service API.

## ADDED Requirements

### Requirement: Homeserver authentication
Every request to the `/_matrix/app/v1/` API SHALL be authenticated with the configured `hs_token`, read from the `Authorization: Bearer` header. A request without credentials SHALL get `401` with errcode `M_UNAUTHORIZED`; a request with a wrong token SHALL get `403` with errcode `M_FORBIDDEN`. Token comparison SHALL be constant-time.

#### Scenario: Missing credentials
- **WHEN** a request reaches `PUT /_matrix/app/v1/transactions/{txnId}` without an `Authorization` header
- **THEN** the SDK responds `401` with `{"errcode":"M_UNAUTHORIZED", ...}` and processes nothing

#### Scenario: Wrong token
- **WHEN** a request carries a bearer token different from the `hs_token`
- **THEN** the SDK responds `403` with `{"errcode":"M_FORBIDDEN", ...}` and processes nothing

#### Scenario: Valid token
- **WHEN** a request carries the configured `hs_token` as bearer token
- **THEN** the request is processed

### Requirement: Transaction reception
The SDK SHALL accept `PUT /_matrix/app/v1/transactions/{txnId}` with a JSON body containing an `events` array, hand every event to event handling, and respond `200` with an empty JSON object once all events have been accepted for dispatch.

#### Scenario: Transaction with several events
- **WHEN** the homeserver sends a transaction with three events
- **THEN** the SDK responds `200 {}` and all three events are dispatched

#### Scenario: Unknown event types
- **WHEN** a transaction contains an event whose type the SDK does not know
- **THEN** the event is still dispatched with its raw content and the transaction succeeds

#### Scenario: Malformed body
- **WHEN** the body is not valid JSON or has no `events` array
- **THEN** the SDK responds `400` with errcode `M_BAD_JSON` and the transaction is not recorded as processed

### Requirement: Idempotent transactions
The SDK SHALL process each transaction id at most once: a transaction id already processed SHALL be answered `200 {}` without dispatching its events again. Concurrent deliveries of the same transaction id SHALL result in a single dispatch.

#### Scenario: Retried transaction
- **WHEN** the homeserver resends a transaction id that was already processed successfully
- **THEN** the SDK responds `200 {}` and no handler is invoked again

#### Scenario: Concurrent duplicates
- **WHEN** two requests with the same transaction id arrive at the same time
- **THEN** both get `200 {}` and the events are dispatched only once

### Requirement: Failed transactions are retried by the homeserver
When the SDK cannot accept a transaction for dispatch (for example the state store is unavailable), it SHALL respond with a `5xx` status and SHALL NOT record the transaction id, so that the homeserver retries it.

#### Scenario: Store failure
- **WHEN** recording the transaction fails
- **THEN** the SDK responds `500` with errcode `M_UNKNOWN` and a later retry of the same id is processed normally

### Requirement: Handler failures do not fail transactions
Errors raised by bot event handlers SHALL NOT change the transaction response.

#### Scenario: Throwing handler
- **WHEN** a handler throws while processing an event of a transaction
- **THEN** the transaction is still answered `200 {}` and recorded as processed

### Requirement: Ping endpoint
The SDK SHALL answer authenticated `POST /_matrix/app/v1/ping` with `200 {}`, accepting an optional `transaction_id` in the body.

#### Scenario: Homeserver ping
- **WHEN** the homeserver calls the ping endpoint with a valid `hs_token`
- **THEN** the SDK responds `200 {}`

### Requirement: Unsupported endpoints
Authenticated requests to `/_matrix/app/v1/` paths that the SDK does not implement, including the third-party lookup endpoints, SHALL get `404` with errcode `M_UNRECOGNIZED`.

#### Scenario: Third-party protocol lookup
- **WHEN** the homeserver calls `GET /_matrix/app/v1/thirdparty/protocol/irc`
- **THEN** the SDK responds `404` with errcode `M_UNRECOGNIZED`
