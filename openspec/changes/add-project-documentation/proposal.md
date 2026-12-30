# Proposal

## Why

The repository has no documentation yet, and the first feature change (`add-appservice-bot-foundation`) is about to start. Setting up the documentation first gives every later change a place to write its user guide, its architecture decisions and its contributor rules, in the same shape as the sibling projects `matrix-sdk-parent` and `vodozemac-java`. Users of the three libraries then find the same layout, tooling and conventions.

## What Changes

- Add the project entry files:
  - `README.md`: status, purpose, module map, links to the site and docs; no SonarCloud badges.
  - `LICENSE` (Apache-2.0) and `CHANGELOG.md` (Keep a Changelog, `[Unreleased]` section, one-line entries).
  - `AGENTS.md` (instructions for AI agents) and `CLAUDE.md` (pointer to `AGENTS.md`).
  - `CONTRIBUTING.md`, `SECURITY.md` and `CODE_OF_CONDUCT.md` (Contributor Covenant).
- Add a MkDocs Material user documentation site in `bot-sdk-docs/` (not a Maven module), with pinned Python requirements and the pages: Home, Installation, Architecture, Roadmap, Compatibility and API reference. Every page describing behavior that is not implemented yet states it explicitly. User-guide pages are added later by the feature change that implements the behavior.
- Add a `pages.yml` GitHub Actions workflow:
  - it builds the site in strict mode on pull requests;
  - it deploys the site to GitHub Pages from `main` and after each release, adding the Javadoc of the latest Maven Central release under `/apidocs/latest/`;
  - it skips deployment while the repository is private.
- Add maintainer documentation in `docs/`:
  - architecture decision records in `docs/architecture/`, taken from the foundation design and the decisions already made (hexagonal layout, transaction delivery, retry, E2EE through application-service extensions), each with an explicit status;
  - `docs/ci-and-release.md`;
  - `docs/synapse-compatibility.md`.
- Re-target the documentation tasks of `add-appservice-bot-foundation`. Its user-guide pages go into the site, its repository setup notes go into `docs/ci-and-release.md`, and the project entry files are no longer created by its task 1.1.

## Capabilities

### New Capabilities

- `project-documentation`: content, entry points and status rules of the user, contributor and maintainer documentation.
- `documentation-site`: build, verification and publication of the user documentation site and of the API reference.

### Modified Capabilities

None (no existing specs).

## Impact

- New files only: root Markdown files, `bot-sdk-docs/`, `docs/`, `.github/workflows/pages.yml`. No Java code.
- New tooling: Python 3 with `mkdocs-material`, the same pinned version as the sibling projects, for local preview and in CI.
- GitHub Pages must be enabled with the "GitHub Actions" source once the repository is public; the site URL is `https://fherbreteau.github.io/bot-sdk-parent/`.
- This change must be merged before `add-appservice-bot-foundation`. That change's `tasks.md` is updated accordingly.
