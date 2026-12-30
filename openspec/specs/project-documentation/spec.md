# project-documentation Specification

## Purpose

Describes the documentation that helps Java developers adopt the bot SDK, contributors work on it, and maintainers understand its decisions, and the rules that keep that documentation truthful about what is implemented.

## Requirements

### Requirement: Repository entry point
The README SHALL state the project purpose, its development status and version, the Java and Spring Boot baseline, the module map, the license, and links to the documentation site, the maintainer documentation, the roadmap and the contributor guide.

#### Scenario: Developer opens the repository
- **WHEN** a developer reads the README
- **THEN** they learn what the SDK does, whether it is usable yet, which modules exist, and where the user documentation is

### Requirement: Implementation status is never overstated
Every documentation page describing a behavior SHALL distinguish implemented behavior from planned behavior; a page or section about behavior that is not implemented SHALL carry a visible "planned" notice naming the change or roadmap item that will deliver it.

#### Scenario: Page about an unimplemented feature
- **WHEN** a user reads a page describing a feature that has not been implemented
- **THEN** the page shows a notice that the feature is planned and links to the roadmap

#### Scenario: Feature becomes implemented
- **WHEN** a change implements a documented behavior
- **THEN** the same change removes the planned notice for that behavior

### Requirement: Roadmap
The documentation SHALL publish a roadmap listing the planned changes in order, each with its goal and status (planned, in progress, done).

#### Scenario: Reader checks what comes next
- **WHEN** a reader opens the roadmap
- **THEN** they see the foundation, the JDBC store, the E2EE steps and observability, each with its status

### Requirement: Architecture decision records
Maintainer documentation SHALL record each structural decision in its own document under `docs/architecture/`, with its status (proposed, accepted, implemented, superseded), context, decision, rejected alternatives and consequences.

#### Scenario: Accepted but not implemented decision
- **WHEN** a decision has been accepted in a change that is not yet implemented
- **THEN** its record shows the status "accepted" and links to the change

#### Scenario: Decision superseded
- **WHEN** a later change replaces a decision
- **THEN** the old record is marked "superseded" with a link to the new one rather than deleted

### Requirement: Contributor guidance
The repository SHALL provide a contributor guide describing prerequisites, build and test commands, the OpenSpec-then-branch-then-pull-request workflow, coding and commit conventions, and how to preview the documentation site; a code of conduct; and instructions for AI agents consistent with the contributor guide.

#### Scenario: New contributor prepares a change
- **WHEN** a contributor follows the contributor guide
- **THEN** they can build the project, preview the site, and open a pull request linked to an OpenSpec change

### Requirement: Security policy
The repository SHALL provide a security policy stating how to report a vulnerability privately, the supported versions, the response process, and the security responsibilities of a bot operator (protection of the `as_token` and `hs_token`, exposure of the application-service endpoint).

#### Scenario: Researcher finds a vulnerability
- **WHEN** someone wants to report a vulnerability
- **THEN** the security policy tells them a private channel to use and what response to expect

### Requirement: Changelog
The repository SHALL keep a changelog following Keep a Changelog with an `[Unreleased]` section, in which each user-visible change adds a single-line entry under a category heading.

#### Scenario: Change with user-visible effect
- **WHEN** a pull request adds or changes user-visible behavior
- **THEN** it adds a one-line entry to the `[Unreleased]` section

### Requirement: Homeserver compatibility notes
Maintainer documentation SHALL state the homeserver versions and configuration the SDK is tested against, including the application-service extensions it relies on and how to enable them, and SHALL mark untested combinations as such.

#### Scenario: Operator prepares a Synapse homeserver
- **WHEN** an operator reads the compatibility notes
- **THEN** they find the tested Synapse version and the configuration needed for the features they use

### Requirement: English documentation
All repository documentation SHALL be written in English.

#### Scenario: New page
- **WHEN** a contributor adds a documentation page
- **THEN** it is written in English
