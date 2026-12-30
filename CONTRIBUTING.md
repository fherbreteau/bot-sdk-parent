# Contributing to the Matrix Bot SDK

Thank you for your interest in contributing! This guide explains how to set up your environment, how changes are planned and reviewed, and the conventions the project follows.

## 📋 Table of Contents

- [Code of Conduct](#-code-of-conduct)
- [How Can I Contribute?](#-how-can-i-contribute)
- [Development Setup](#-development-setup)
- [Change Workflow](#-change-workflow)
- [Pull Request Process](#-pull-request-process)
- [Coding Standards](#-coding-standards)
- [Commit Message Guidelines](#️-commit-message-guidelines)
- [Documentation](#-documentation)
- [Testing](#-testing)

## 📜 Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.

## 🤔 How Can I Contribute?

### Reporting Bugs

Open a GitHub issue with:
- the SDK version;
- the Java and Spring Boot versions;
- the homeserver and its version;
- the steps to reproduce;
- the expected and actual behavior;
- relevant logs, **with every token removed**.

Security vulnerabilities must **not** be reported in public issues: follow the [security policy](SECURITY.md).

### Suggesting Enhancements

Open a GitHub issue describing the use case, the behavior you expect, and how it fits the [roadmap](bot-sdk-docs/docs/roadmap.md).

### Pull Requests

Every change goes through a pull request linked to an OpenSpec change (see [Change Workflow](#-change-workflow)).

## 💻 Development Setup

### Prerequisites

- **Java 25+** (required by `vodozemac-java`)
- **Maven**, through the bundled Maven wrapper (`./mvnw`). *Planned: created by `add-appservice-bot-foundation`.*
- **Docker**, for the Synapse integration tests run with Testcontainers
- **Python 3**, for the documentation site
- **[OpenSpec](https://github.com/Fission-AI/OpenSpec) CLI**, to plan and validate changes
- **Git**

### Access to the `matrix-sdk-parent` snapshots

> **Planned**: this applies once the Maven build exists (`add-appservice-bot-foundation`).

The SDK depends on `matrix-sdk-parent` snapshots, which are published on GitHub Packages. Reading them requires a GitHub personal access token (classic) with the `read:packages` scope, declared in `~/.m2/settings.xml`. The server id is defined by the build of `add-appservice-bot-foundation` and documented here when it lands.

### Build the Project

> **Planned**: the Maven build is created by `add-appservice-bot-foundation`.

```bash
./mvnw clean verify        # full build: formatting, tests, coverage, architecture rules
./mvnw spotless:apply      # fix formatting before committing
```

### Documentation Site

The user documentation lives in [`bot-sdk-docs/`](bot-sdk-docs/README.md) (MkDocs Material). It is deployed to <https://fherbreteau.github.io/bot-sdk-parent/> from `main`. To preview it locally:

```bash
cd bot-sdk-docs
python3 -m venv .venv && . .venv/bin/activate
python3 -m pip install -r requirements.txt
mkdocs serve            # live preview on http://127.0.0.1:8000
mkdocs build --strict   # what the CI runs: fails on broken links and missing snippets
```

## 🧭 Change Workflow

1. **Plan**: any change to code or behavior starts with an OpenSpec change in `openspec/changes/<change-name>/`, containing a proposal, delta specs, a design when applicable, and tasks. Check it with `openspec validate <change-name> --strict` and get it reviewed before implementing. Urgent fixes still need a minimal but valid plan first.
2. **Branch**: from an up-to-date `main`, create `feat/<change-name>` or `fix/<change-name>`. Never push directly to `main`.
3. **Implement** only what the plan describes, ticking the tasks as they are done.
4. **Open a pull request** that links the OpenSpec change.
5. **Verify, then archive**: before archiving, the implementation is verified against the change and every critical issue is resolved.

Purely editorial documentation changes may skip OpenSpec, but still need a branch and a pull request.

## 🔄 Pull Request Process

1. **Ensure the build passes**: `./mvnw clean verify` (planned), and `mkdocs build --strict` when the site changed.
2. **Update the documentation**: guide pages, the "Planned" notices, architecture decision records and the roadmap (see [Documentation](#-documentation)).
3. **Add a changelog line** under `[Unreleased]` in [`CHANGELOG.md`](CHANGELOG.md) for every user-visible change.
4. **Follow the coding standards** and **commit message guidelines** below.
5. **Open the pull request** with a clear title, a description, and a link to the OpenSpec change and related issues.
6. **Address review feedback** promptly.

## 📝 Coding Standards

### Java

- **Hexagonal architecture**:
  - Domain and application modules never depend on Spring, servlet APIs or `matrix-core`.
  - Adapters never depend on each other.
  - These rules are checked by ArchUnit (planned).
- **Formatting**: Spotless with the shared Eclipse formatter profile; the build fails on unformatted code (planned).
- **Imports**: import every referenced type and use simple names; use a fully qualified name only on a name clash.
- **Javadoc** on every public and protected element of the published modules.
- **Names**: meaningful names, accessors without the `get` prefix for value types, records for immutable data.
- **Secrets**: never log or put the `as_token` or `hs_token` in an exception message.

### General

- **English only**: code, comments, documentation and commit messages.
- **Consistent style**: follow existing patterns.
- **Avoid magic numbers**: use named constants or configuration properties.

## ✍️ Commit Message Guidelines

The project uses [Conventional Commits](https://www.conventionalcommits.org/).

### Format

```text
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: new feature
- `fix`: bug fix
- `docs`: documentation changes
- `style`: formatting only
- `refactor`: code changes that neither fix bugs nor add features
- `perf`: performance improvements
- `test`: adding or updating tests
- `build`: build system or dependencies
- `ci`: continuous integration
- `chore`: maintenance tasks

### Examples

```text
docs(site): add the event handler guide

Describes interface and annotated handlers, filters and per-room ordering.
```

```text
fix(appservice-web): answer 403 for a wrong hs_token

The interceptor answered 401 for every authentication failure.
```

## 📚 Documentation

- **User guide**: pages live in [`bot-sdk-docs/docs/`](bot-sdk-docs/docs/). The feature change that implements a behavior writes its guide page and adds it to the navigation. Examples are included from compiled files with `--8<--` snippets.
- **Status**: a page describing behavior that is not implemented carries a "Planned" admonition. The implementing change removes it and updates the [roadmap](bot-sdk-docs/docs/roadmap.md).
- **Architecture decisions**: records in [`docs/architecture/`](docs/architecture/) carry a status (`proposed`, `accepted`, `implemented`, `superseded by …`). Update them when a decision is implemented or changed; never delete them.

## 🧪 Testing

> **Planned**: test infrastructure is created by `add-appservice-bot-foundation`.

### Running Tests

```bash
./mvnw test                                          # unit tests
./mvnw verify                                        # unit and integration tests (Docker required)
./mvnw -pl bot-sdk-application test -Dtest=SomeTest  # one test class
```

### Writing Tests

- JUnit Jupiter and AssertJ.
- Prefer hand-written test doubles (fakes) over mocking frameworks.
- Each scenario of an OpenSpec spec should map to at least one test.
- Integration tests run against a real Synapse homeserver in Testcontainers.

## 🙏 Thanks!

Every contribution — code, documentation, bug reports or ideas — is appreciated.
