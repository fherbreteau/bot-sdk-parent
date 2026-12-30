# Design

## Context

The repository contains only `openspec/`, and `main` has no commit yet. The reference layouts are:

- **`matrix-sdk-parent`**
  - `README.md` and `matrix-docs/`: MkDocs Material, not a Maven module. It has `mkdocs.yml`, `docs/`, `requirements.in`/`requirements.txt` pinned to `mkdocs-material==9.7.7`, and a `README.md` explaining local preview.
  - `docs/`: `architecture/*.md` with a "Status:" line, `ci-and-release.md`, `synapse-compatibility.md`, `plans/`.
  - `.github/workflows/pages.yml`, a workflow that:
    - builds with `mkdocs build --strict`;
    - fetches the Javadoc jars of the latest Central release with `curl` from `repo1.maven.org` and unzips them under `site/apidocs/latest/<module>/`;
    - deploys with `actions/configure-pages`, `upload-pages-artifact` and `deploy-pages`;
    - is skipped while the repository is private;
    - also runs after a successful `Release`.
  - `AGENTS.md`, with `CLAUDE.md` importing it via `@AGENTS.md`.
- **`vodozemac-java`**: same site pattern in `site/`, plus `CONTRIBUTING.md`, `SECURITY.md` and `CODE_OF_CONDUCT.md` (Contributor Covenant), with emoji section headings.

The foundation change `add-appservice-bot-foundation` is planned but not implemented, so every behavior page here describes planned behavior.

## Goals / Non-Goals

**Goals:**
- The same look, tooling and workflow as the sibling sites, so maintenance knowledge transfers between them.
- A documentation skeleton in which each later change has an obvious place to write.

**Non-Goals:**
- No user-guide content for unimplemented features. Each feature change writes its own guide pages.
- No compiled code snippets yet. The snippet mechanism is prepared (D4) and used once the sample module exists.
- No SonarCloud, no versioned docs (`mike`), no translation.

## Decisions

### D1. Site in `bot-sdk-docs/`, outside the Maven reactor

The site lives in `bot-sdk-docs/`, following the `bot-sdk-*` naming of the modules, like `matrix-docs`. It is not listed in the root `pom.xml` modules, so documentation edits never trigger a Java build. Its contents:
- `mkdocs.yml`;
- `requirements.in` (`mkdocs-material`) and `requirements.txt` (pinned `mkdocs-material==9.7.7`, the version used by both sibling projects; Dependabot updates it through the `pip` ecosystem);
- `docs/`;
- `README.md`.

`mkdocs.yml` copies the matrix configuration: Material theme with light/dark palettes (indigo), `content.code.copy`, `navigation.sections`, `navigation.top`, `navigation.footer`, and the extensions `admonition`, `pymdownx.highlight`, `pymdownx.superfences`, `pymdownx.snippets` (`base_path: ['.', '..']`, `check_paths: true`) and `tables`. The site metadata points at `bot-sdk-parent`.

*Alternative rejected*: `site/` like vodozemac. It is less explicit in a multi-module repository and inconsistent with `matrix-docs`.

### D2. Navigation and "planned" convention

```yaml
nav:
  - Home: index.md
  - Installation: installation.md
  - Architecture: architecture.md
  - User guide:
      - Overview: guide/index.md
  - Roadmap: roadmap.md
  - Compatibility: compatibility.md
  - API reference: api.md
```

- `guide/index.md` lists the guide pages planned by the foundation change (configuration, event handlers, acting as users, homeserver queries). It links to the roadmap instead of to pages that do not exist yet, which `--strict` would reject.
- Unimplemented behavior is flagged with a Material admonition:

  ```markdown
  !!! warning "Planned"
      Delivered by `add-appservice-bot-foundation` — see the [roadmap](roadmap.md).
  ```

  `AGENTS.md` and `CONTRIBUTING.md` require the implementing change to remove it.
- `architecture.md` is the user-level view: the hexagonal layers, the module map and the request flow (homeserver → transaction endpoint → dispatcher → handlers → messaging → homeserver). Diagrams are plain text, in the matrix style. The page links to `docs/architecture/` on GitHub for the detailed records.
- `installation.md` covers the requirements (Java 25, Spring Boot 4) and the starter dependency snippet, marked planned. It also explains how to consume the snapshots from GitHub Packages with a token, since `matrix-sdk-parent` is still snapshot-only.
- `compatibility.md` gives the Java, Spring Boot, `matrix-sdk-parent`, `vodozemac-java` and homeserver baselines, and links to `docs/synapse-compatibility.md`.

### D3. Architecture decision records

`docs/architecture/` uses the matrix format: a title, a `Status:` line (`proposed` | `accepted` | `implemented` | `superseded by …`), Context, Decision, Alternatives, Consequences and Sources. Initial records, all `accepted` and linking to `add-appservice-bot-foundation`, are taken from its `design.md`:

| File | Source |
|---|---|
| `hexagonal-module-layout.md` | D1, D2 (modules, dependency rules, `matrix-model` shared kernel, ports) |
| `transaction-delivery.md` | D3, D4 (claim/enqueue/ack, at-most-once, per-room ordering) |
| `appservice-http-api.md` | D5 (endpoints, `hs_token`, `JsonCodec` decoding) |
| `virtual-users.md` | D6, D7 (targeting, on-demand registration) |
| `homeserver-retry.md` | D8 (retry in the matrix-client adapter, replaceable policy) |
| `configuration-and-registration.md` | D9 (properties, validation, export-only) |
| `event-handler-annotation.md` | D11 |
| `e2ee-through-appservice-extensions.md` | User decision: E2EE uses MSC2409/MSC3202 rather than per-user `/sync`. Status `accepted`, with a note that the detailed design will come with the E2EE changes. |

`docs/README.md` indexes the records and maintainer documents. The foundation change moves each record to `implemented` when its code lands; a task for this is added to its `tasks.md`.

*Alternative rejected*: pointing to `openspec/changes/*/design.md` only. Change folders are archived and are not meant as durable reference documentation.

### D4. Snippets from real files

`pymdownx.snippets` with `base_path: ['.', '..']` lets pages include files of the repository (for example `--8<-- "bot-sdk-sample/src/main/resources/application.yml"`), and `check_paths: true` fails the build on a missing file. No snippet is used in this change, since no code exists yet. The foundation change uses them for its guide pages, so examples are the compiled sample code. This closes the "examples not compiled" gap that `matrix-docs/README.md` acknowledges.

### D5. `pages.yml` workflow

The workflow copies matrix-sdk-parent's `pages.yml`, including its SHA-pinned actions. The differences:
- Triggers: `pull_request` (paths `bot-sdk-docs/**` and `.github/workflows/pages.yml`) runs a `build` job only. `push` on `main` (same paths), `workflow_run` after `Release` and `workflow_dispatch` run `build` and `deploy`.
- The `build` job runs `mkdocs build --strict` and then, outside pull requests, fetches the Javadoc. The loop goes over the published modules: `bot-sdk-domain`, `bot-sdk-application`, `bot-sdk-adapter-matrix-client`, `bot-sdk-adapter-appservice-web`, `bot-sdk-adapter-store-memory` and `bot-sdk-spring-boot-autoconfigure`. A module without release metadata on Central is skipped with a log line. The job then uploads the Pages artifact.
- The `deploy` job carries the matrix condition: public repository, and a successful `workflow_run`.
- `permissions: contents: read` at the top level; `pages: write` and `id-token: write` only on `deploy`.

`.github/dependabot.yml` is created with the `github-actions` and `pip` (`/bot-sdk-docs`) ecosystems. The foundation change later adds `maven`.

### D6. Root files

- `README.md`: the matrix structure without SonarCloud badges. It has a Build badge (once the workflow exists) and a Pages badge, a status line, "Why this SDK?", an architecture tree, a documentation section and links.
- `CHANGELOG.md`: the matrix header and category headings (⚠️ Breaking changes, 🚀 Features, 🐛 Bug fixes, 📚 Documentation, 🔧 Build). The first entry is under 📚 for this change.
- `AGENTS.md`: the matrix sections, adapted:
  - branch and change workflow;
  - language (English);
  - documentation rules: planned notices, ADR status, changelog line;
  - build and tests (placeholder until the foundation exists);
  - code map (planned modules);
  - architecture documents.
- `CLAUDE.md`: `@AGENTS.md`.
- `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`: the vodozemac structure with emoji headings.
  - `SECURITY.md` replaces the cryptography and heap sections with bot-operator concerns: token handling, exposure of the `/_matrix/app` endpoint (homeserver-only network access, TLS), namespace exclusivity, and log hygiene. Reports go through private GitHub Security Advisories.
  - `CODE_OF_CONDUCT.md` uses Contributor Covenant 2.1, with the GitHub profile as contact channel. No e-mail address is written in the repository.
- `LICENSE`: Apache-2.0 full text, as in the siblings.
- `.gitignore`: Maven `target/`, IDE files, `bot-sdk-docs/site/`, Python virtual environments.

### D7. Re-targeting the foundation change

`add-appservice-bot-foundation/tasks.md` is updated in this planning step, not at implementation:
- 1.1 keeps only the branch creation. Root files and `.gitignore` already exist.
- 2.5 writes the repository setup into `docs/ci-and-release.md`.
- 5.5, 6.4, 7.2, 8.5 and 10.3 write into `bot-sdk-docs/docs/guide/*.md`, add the pages to the navigation, and use snippets from the sample.
- 11.5 updates the roadmap status, the README module list and the ADR statuses instead of creating `docs/roadmap.md`.

## Risks / Trade-offs

- **[Documentation drifts from the plan]** The ADRs duplicate `design.md` content. → The ADRs are the durable copy. Foundation tasks update them when the code lands, and `AGENTS.md` says that a change altering a decision must update or supersede its ADR.
- **[Site published while the project is unusable]** → The Home page and the README state the development status prominently, and every behavior page carries the "Planned" admonition.
- **[Pages deployment fails on a fresh repository]** GitHub Pages must be enabled with the "GitHub Actions" source. → This is documented in `docs/ci-and-release.md`, and the deploy job only runs on a public repository.
- **[Synapse facts age quickly]** → `docs/synapse-compatibility.md` dates its facts and cites the Synapse documentation; flags not verified by an integration test are marked "untested".

## Migration Plan

Greenfield. This change merges first, on `feat/add-project-documentation`, which also makes the first commit on `main`. After the repository is public, enable Pages (source: GitHub Actions) and run the workflow manually once.

## Open Questions

- The exact Synapse version and experimental flags to record as "tested". They are filled in by the foundation's integration tests. Until then the document lists them as "untested", with links to the Synapse documentation.
