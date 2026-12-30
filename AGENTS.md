# Instructions for AI agents

The Matrix bot SDK is a Spring Boot library for writing bots that connect to a Matrix homeserver as an **application service** and act for many virtual users. It is built on [`matrix-sdk-parent`](https://github.com/fherbreteau/matrix-sdk-parent), the Matrix client, and [`vodozemac-java`](https://github.com/fherbreteau/vodozemac-java), the crypto bindings. Its modules follow a hexagonal architecture.

Status: **under development**. No Java code exists yet. The first feature change is `add-appservice-bot-foundation` (see [`openspec/changes/`](openspec/changes/) and the [roadmap](bot-sdk-docs/docs/roadmap.md)).

## Branch and change workflow

- Start from an up-to-date `main` and create a dedicated branch for every change: `feat/<change-name>` or `fix/<change-name>`.
- Never commit or push directly to `main`; every change, including editorial documentation, goes through a pull request.
- Before changing code or software behavior, create and review a complete OpenSpec change: proposal, delta specs, design when applicable, and implementation tasks. Validate it with `openspec validate <change> --strict`, then implement only that plan.
- For urgent fixes, create a minimal but valid OpenSpec plan before touching code; do not plan after the fact.
- Purely editorial documentation changes may omit OpenSpec, but still require a dedicated branch and pull request.
- Link the OpenSpec change from the pull request and keep the branch and change names aligned.
- Before archiving a change, verify the implementation against it (OpenSpec verify workflow) and resolve every critical issue.

## Expected role

The AI acts as software architect, reviewer, Matrix and Spring expert, test writer and documentation writer. Only modify production code when explicitly asked to, or when implementing an approved OpenSpec change.

## Language

This is a public open-source project: **everything written in the repository must be in English**, even when the conversation with the user happens in another language. This covers:

- class, method, field and package names;
- Javadoc and code comments;
- exception and log messages;
- test names and `@DisplayName` values;
- Markdown files: README, site pages, architecture records, OpenSpec artifacts;
- commit messages.

When reviewing, report any non-English content as a finding.

## Documentation rules

- **Never overstate the implementation status.**
  - A page or section describing behavior that is not implemented carries a "Planned" admonition naming the change that delivers it and linking to the roadmap:

    ```markdown
    !!! warning "Planned"
        Delivered by `add-appservice-bot-foundation` — see the [roadmap](roadmap.md).
    ```

  - The change that implements the behavior removes the admonition and updates the roadmap status.
- **User guide**: each feature change writes its own guide pages in [`bot-sdk-docs/docs/guide/`](bot-sdk-docs/docs/guide/) and adds them to the navigation in `bot-sdk-docs/mkdocs.yml`.
  - Examples are included from real, compiled files with `--8<-- "<path from the repository root>"` snippets rather than written inline.
  - `mkdocs build --strict` must pass.
- **Architecture decision records**: each structural decision has a record in [`docs/architecture/`](docs/architecture/) with a `Status:` line (`proposed`, `accepted`, `implemented`, `superseded by …`).
  - A change that implements a decision moves it to `implemented`.
  - A change that alters a decision updates its record, or supersedes it with a new one.
  - Never delete a superseded record.
  - Records link to the OpenSpec change that decided them. Archiving a change moves it under `openspec/changes/archive/`, so update those links in the same pull request.
- **Changelog**: each user-visible change adds a single-line entry under the right category heading of the `[Unreleased]` section of [`CHANGELOG.md`](CHANGELOG.md).
- **Compatibility**: [`docs/synapse-compatibility.md`](docs/synapse-compatibility.md) separates what is tested from what is not. Only mark a combination "tested" when an integration test covers it.
- **Secrets**: never write a real token, password or e-mail address in the repository, including examples and test fixtures.

## Build and tests

> **Planned** — the Maven build is created by `add-appservice-bot-foundation`. Until then, only the documentation can be built.

```bash
# Documentation site
cd bot-sdk-docs
python3 -m pip install -r requirements.txt
mkdocs build --strict
```

Planned Java build:
- Java 25, Maven wrapper: `./mvnw clean verify` for the full build, including Spotless, JaCoCo at 80% line coverage per published module, ArchUnit rules and Synapse integration tests with Testcontainers.
- Tests use JUnit Jupiter and AssertJ, with hand-written test doubles rather than Mockito, as in `matrix-sdk-parent`.
- `matrix-sdk-parent` snapshots come from GitHub Packages and need a read token in `~/.m2/settings.xml` (see [`CONTRIBUTING.md`](CONTRIBUTING.md)).

## Code map (planned)

Base package: `io.github.fherbreteau.matrix_bot`. See [`docs/architecture/hexagonal-module-layout.md`](docs/architecture/hexagonal-module-layout.md).

| Module | Layer |
|---|---|
| `bot-sdk-domain` | Domain model: virtual-user policy, bot events, targeting rules. Depends only on `matrix-model`. |
| `bot-sdk-application` | Use cases, inbound and outbound ports, bot SPI (handlers, query strategies). Framework-free. |
| `bot-sdk-adapter-matrix-client` | Outbound adapter to the homeserver on top of `matrix-sdk-parent`, including retries. |
| `bot-sdk-adapter-appservice-web` | Inbound adapter: Spring MVC endpoints of the Application Service API. |
| `bot-sdk-adapter-store-memory` | In-memory state stores. |
| `bot-sdk-spring-boot-autoconfigure` | Spring Boot auto-configuration, properties, `@MatrixEventHandler`. |
| `bot-sdk-spring-boot-starter` | Starter (dependencies only). |
| `bot-sdk-bom` | Bill of materials. |
| `bot-sdk-sample` | Sample bot (not published). |
| `bot-sdk-integration-tests` | Synapse integration tests and architecture rules (not published). |
| `bot-sdk-docs` | MkDocs Material user documentation site (not a Maven module). |

Dependency rules, to be enforced by ArchUnit:
- The domain and application modules never depend on Spring, servlet APIs or `matrix-core`.
- Adapters never depend on each other.

## Architecture documents

The index is in [`docs/README.md`](docs/README.md). Every record is currently **accepted** and not implemented:
- [`hexagonal-module-layout.md`](docs/architecture/hexagonal-module-layout.md)
- [`transaction-delivery.md`](docs/architecture/transaction-delivery.md)
- [`appservice-http-api.md`](docs/architecture/appservice-http-api.md)
- [`virtual-users.md`](docs/architecture/virtual-users.md)
- [`homeserver-retry.md`](docs/architecture/homeserver-retry.md)
- [`configuration-and-registration.md`](docs/architecture/configuration-and-registration.md)
- [`event-handler-annotation.md`](docs/architecture/event-handler-annotation.md)
- [`e2ee-through-appservice-extensions.md`](docs/architecture/e2ee-through-appservice-extensions.md)

Other maintainer documents:
- [`docs/ci-and-release.md`](docs/ci-and-release.md): workflows and one-time repository setup.
- [`docs/synapse-compatibility.md`](docs/synapse-compatibility.md): homeserver requirements and test status.
