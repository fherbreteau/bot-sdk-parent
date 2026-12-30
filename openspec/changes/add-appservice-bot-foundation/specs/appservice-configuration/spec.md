# Spec Delta

## Purpose

Describes how a bot declares its application-service identity (homeserver, tokens, namespaces) and how the SDK validates it and produces the registration file the homeserver needs.

## ADDED Requirements

### Requirement: Application-service properties
The SDK SHALL read the application-service configuration from externalized properties: homeserver URL, homeserver server name, application-service id, public URL at which the homeserver reaches the bot, `as_token`, `hs_token`, sender localpart, user namespaces, alias namespaces, room namespaces and the rate-limited flag.

#### Scenario: Complete configuration
- **WHEN** the application starts with all required properties set
- **THEN** the SDK uses them to connect to the homeserver and to serve the application-service API

### Requirement: Configuration validation at startup
The SDK SHALL refuse to start when the configuration is invalid, reporting every problem in one message. Invalid cases include a missing required property, an `as_token` equal to the `hs_token`, an invalid namespace regex, and a sender localpart that is not a valid Matrix localpart.

#### Scenario: Missing token
- **WHEN** the application starts without an `hs_token`
- **THEN** startup fails with a message naming the missing property

#### Scenario: Identical tokens
- **WHEN** the `as_token` and the `hs_token` have the same value
- **THEN** startup fails with a message stating that the tokens must differ

#### Scenario: Invalid namespace regex
- **WHEN** a user namespace regex does not compile
- **THEN** startup fails with a message naming the namespace entry and the regex error

### Requirement: Secrets are never exposed
The SDK SHALL NOT write the `as_token` or the `hs_token` to logs, error messages, configuration dumps or exception text, except into the registration file when explicitly requested.

#### Scenario: Configuration logged at startup
- **WHEN** the SDK logs its effective configuration
- **THEN** both tokens appear masked

### Requirement: Registration file generation
The SDK SHALL generate a registration YAML document conforming to the Matrix Application Service API registration format, containing `id`, `url`, `as_token`, `hs_token`, `sender_localpart`, `namespaces` (users, aliases, rooms with `regex` and `exclusive`) and `rate_limited`, derived from the configuration.

#### Scenario: Export at startup
- **WHEN** the application starts with a registration output path configured
- **THEN** the SDK writes the registration YAML to that path, overwriting any previous file, and logs the path without the tokens

#### Scenario: Export-only mode
- **WHEN** the application starts with registration export enabled in export-only mode
- **THEN** the SDK writes the file and the application exits with status 0 without connecting to the homeserver

#### Scenario: Round trip
- **WHEN** the generated file is parsed back
- **THEN** every value equals the corresponding configured value
