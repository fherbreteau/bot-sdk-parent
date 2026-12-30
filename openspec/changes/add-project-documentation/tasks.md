# Tasks

## 1. Repository bootstrap

- [x] 1.1 Create branch `feat/add-project-documentation`, add `.gitignore` (Maven `target/`, IDE files, `bot-sdk-docs/site/`, Python virtual environments) and the Apache-2.0 `LICENSE` copied from `matrix-sdk-parent`; verify `git status` lists both files and `bot-sdk-docs/site/` is ignored
- [x] 1.2 Write `CHANGELOG.md` (Keep a Changelog header, one-line-entry rule, `[Unreleased]` with category headings and a 📚 entry for this change); verify the format matches `matrix-sdk-parent/CHANGELOG.md`

## 2. Contributor and agent guidance

- [x] 2.1 Write `AGENTS.md` (branch and change workflow, English only, documentation rules: planned admonition, ADR status, changelog line; build and tests placeholder; planned code map; architecture documents) and `CLAUDE.md` containing `@AGENTS.md`; verify every rule in `openspec/config.yaml` appears in `AGENTS.md`
- [x] 2.2 Write `CONTRIBUTING.md` (vodozemac structure: prerequisites Java 25, Maven wrapper, Docker, Python for the site; build/test commands; OpenSpec → branch → PR workflow; coding and Conventional Commit conventions; site preview; testing) consistent with `AGENTS.md`; verify the site preview commands it documents work as written
- [x] 2.3 Write `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1, contact via GitHub profile, no e-mail address) and `SECURITY.md` (private GitHub Security Advisories, supported versions, response process, bot-operator responsibilities: `as_token`/`hs_token` protection, homeserver-only access and TLS for `/_matrix/app`, namespace exclusivity, log hygiene); verify both satisfy the project-documentation spec scenarios "Security policy" and "Contributor guidance"

## 3. Documentation site

- [x] 3.1 Create `bot-sdk-docs/` with `requirements.in`, `requirements.txt` (`mkdocs-material==9.7.7`), `mkdocs.yml` (matrix theme and extensions, site URL `https://fherbreteau.github.io/bot-sdk-parent/`, snippets `base_path: ['.', '..']` with `check_paths: true`, navigation of design D2) and `README.md` (local preview and strict build commands, not a Maven module); verify `mkdocs build --strict` succeeds once the pages of 3.2 exist
- [x] 3.2 Write `index.md` (purpose, status banner, feature overview with "Planned" admonitions), `installation.md` (Java 25, Spring Boot 4, planned starter snippet, GitHub Packages snapshot access for `matrix-sdk-parent`), `architecture.md` (hexagonal layers, module map, request flow, links to `docs/architecture/`), `guide/index.md` (planned guide pages pointing to the roadmap), `roadmap.md` (foundation, JDBC store, E2EE device identity, MSC2409/MSC3202, Olm, Megolm, device tracking, observability, with status), `compatibility.md` and `api.md` (Javadoc under `/apidocs/latest/`, explanation while unreleased); verify `mkdocs build --strict` passes and every behavior page shows the "Planned" admonition
- [x] 3.3 Check the strict build catches errors: add a temporary broken link and a missing snippet path; verify both make `mkdocs build --strict` fail, then remove them

## 4. Maintainer documentation

- [x] 4.1 Write the architecture decision records of design D3 in `docs/architecture/` (status, context, decision, alternatives, consequences, sources; status `accepted`, linking to `add-appservice-bot-foundation`), including `e2ee-through-appservice-extensions.md`; verify each record has a status line and its content matches the foundation `design.md`
- [x] 4.2 Write `docs/synapse-compatibility.md` (baseline Matrix spec versions needed by the SDK, application-service extensions MSC2409/MSC3202 and the Synapse settings to enable them, everything marked "untested" with dated links to the Synapse documentation)
- [x] 4.3 Write `docs/ci-and-release.md` (workflow table with `pages.yml` now and the planned build/snapshot/release workflows marked planned; one-time GitHub setup: Pages source "GitHub Actions", repository visibility, secrets to be added by the foundation) and `docs/README.md` indexing all maintainer documents; verify every relative link resolves (for example with a link checker or `grep` of targets)

## 5. Publication workflow

- [x] 5.1 Add `.github/workflows/pages.yml` per design D5 (PR build-only job, deploy on main/after Release/manual, private-repository skip, Javadoc fetch loop over published modules skipping unreleased ones, least-privilege permissions, actions pinned to the same SHAs as `matrix-sdk-parent`); verify with `actionlint` and by running the build and Javadoc steps locally (`mkdocs build --strict`, then the fetch script, which must log "no release yet" for every module and exit 0)
- [x] 5.2 Add `.github/dependabot.yml` with the `github-actions` and `pip` (`/bot-sdk-docs`) ecosystems; verify the file validates against the Dependabot schema

## 6. Entry point and final check

- [x] 6.1 Write `README.md` (title, Pages badge, status `under development` / `1.0.0-SNAPSHOT`, purpose, "Why this SDK?", planned module tree, documentation links to the site, `docs/`, roadmap, contributing, security, license; no SonarCloud badges); verify every link resolves locally
- [x] 6.2 Run a final pass: `mkdocs build --strict` passes, no non-English content, no page presents planned behavior as implemented, no e-mail address or token in any file; verify by review and `grep`

## Workflow follow-up

- Open a pull request for `feat/add-project-documentation` linking this change (requires the GitHub repository; confirm before creating or pushing).
- After the repository is public, enable GitHub Pages with the "GitHub Actions" source and run `pages.yml` manually once.
- Verify the implementation against this change (verify workflow) and resolve every critical issue.
- Archive the change after the verification passes and the pull request is merged, then start `add-appservice-bot-foundation`.
