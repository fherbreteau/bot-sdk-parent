# Spec Delta

## Purpose

Defines how the bot SDK is structured, built, verified and published, so that its hexagonal architecture stays enforced and consumers get it from standard Maven repositories.

## ADDED Requirements

### Requirement: Hexagonal module layout
The project SHALL be a Maven multi-module build whose modules map to hexagonal layers: a domain module, an application module (use cases and ports), one module per adapter, a Spring Boot auto-configuration module, a starter, a BOM, a sample bot and an integration-test module.

#### Scenario: Building the full project
- **WHEN** a developer runs the Maven wrapper `verify` goal at the repository root
- **THEN** every module builds in dependency order and the build succeeds without additional local setup other than repository credentials

### Requirement: Framework-free core
The domain and application modules SHALL NOT depend on Spring, on any HTTP technology, or on the Matrix client implementation; they MAY depend only on the JDK and the Matrix model library.

#### Scenario: Forbidden dependency introduced in the core
- **WHEN** a class of the domain or application module references a Spring, servlet or Matrix client implementation type
- **THEN** the build fails with an architecture rule violation naming the offending class

#### Scenario: Adapters do not depend on each other
- **WHEN** an adapter module references a type of another adapter module
- **THEN** the build fails with an architecture rule violation

### Requirement: Toolchain baseline
The project SHALL compile and run with Java 25 and SHALL target Spring Boot 4.x.

#### Scenario: Building with an older JDK
- **WHEN** the build is started with a JDK older than 25
- **THEN** the build fails early with a message stating that Java 25 is required

### Requirement: Quality gates
The `verify` build SHALL fail when source formatting does not match the project formatter, or when line coverage of any published module is below 80%.

#### Scenario: Unformatted source
- **WHEN** a contributor pushes a source file that does not follow the project formatting
- **THEN** the build fails and reports the file

#### Scenario: Insufficient coverage
- **WHEN** a published module's line coverage drops below 80%
- **THEN** the build fails and reports the module and its coverage

### Requirement: Continuous integration
Every pull request and every push to `main` SHALL run the full `verify` build, including integration tests against a real homeserver, on GitHub Actions.

#### Scenario: Pull request with failing tests
- **WHEN** a pull request causes a unit or integration test to fail
- **THEN** the CI check fails and reports the failing test

### Requirement: Artifact publication
Published artifacts SHALL use the groupId `io.github.fherbreteau` and the Apache-2.0 license. Snapshots built from `main` SHALL be published to GitHub Packages; releases SHALL be published, signed, to Maven Central. The sample and integration-test modules SHALL NOT be published.

#### Scenario: Push to main
- **WHEN** a commit is pushed to `main` and the build succeeds
- **THEN** the snapshot artifacts of the published modules are deployed to GitHub Packages

#### Scenario: Release
- **WHEN** a release is prepared from the release workflow
- **THEN** a version tag is created and the signed release artifacts of the published modules are deployed to Maven Central

### Requirement: Starter and BOM
The SDK SHALL provide a starter artifact that, added as the only SDK dependency of a Spring Boot application, brings a working application-service bot runtime, and a BOM that aligns the versions of all SDK modules and of the Matrix client and crypto libraries.

#### Scenario: Minimal bot application
- **WHEN** a Spring Boot application declares only the starter and the required configuration properties
- **THEN** it starts, serves the application-service API and can dispatch events to handlers

### Requirement: Sample bot
The repository SHALL contain a runnable sample bot demonstrating configuration, registration file generation, event handlers and acting as several virtual users.

#### Scenario: Running the sample against a test homeserver
- **WHEN** the sample is run against the integration-test homeserver and a user sends a message mentioning a virtual user
- **THEN** that virtual user replies in the room
