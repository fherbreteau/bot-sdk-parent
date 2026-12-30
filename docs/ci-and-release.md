# Continuous integration and release

How the GitHub Actions workflows build, check, document and release the project, and what a maintainer must set up once on GitHub and Maven Central.

## Workflows

| Workflow | File | Triggers | What it does | Status |
|---|---|---|---|---|
| GitHub Pages | [`pages.yml`](../.github/workflows/pages.yml) | pull request touching the site (build only); push on `main` touching the site; after a successful *Release*; manual | Builds the MkDocs site of [`bot-sdk-docs`](../bot-sdk-docs/README.md) (`mkdocs build --strict`). Outside pull requests, it also adds the Javadoc of the latest Maven Central release of each published module under `/apidocs/latest/<module>/`, then deploys to <https://fherbreteau.github.io/bot-sdk-parent/>. | in place |
| Dependabot | [`dependabot.yml`](../.github/dependabot.yml) | weekly | Updates the pinned GitHub Actions and the Python requirements of the site. | in place |
| Build | `build.yml` | push and pull request on `main`; called by *Release* | `./mvnw verify` on JDK 25: formatting, compilation, unit tests, Synapse integration tests, JaCoCo coverage, ArchUnit rules. | planned (`add-appservice-bot-foundation`) |
| Security Scanning | `security.yml` | push and pull request on `main`; every Monday | CodeQL analysis of the Java code; Trivy scan of the dependencies (`CRITICAL` and `HIGH`). Results go to the **Security** tab and do not fail the build; in a private repository, CodeQL is skipped and Trivy only prints its report. | planned (`add-appservice-bot-foundation`) |
| Publish Snapshot | `snapshot.yml` | after a successful *Build* of a push to `main` | Deploys the snapshot of the published modules to GitHub Packages (`-Psnapshot`). | planned (`add-appservice-bot-foundation`) |
| Prepare Release | `prepare-release.yml` | manual, with the version | Updates `CHANGELOG.md` and the project version, pushes the `vX.Y.Z` tag, then moves `main` to the next development version. | planned (`add-appservice-bot-foundation`) |
| Release | `release.yml` | push of a `v*.*.*` tag | Runs *Build* on the tag, then publishes the signed artifacts to Maven Central (`-Prelease`) and creates the GitHub release. | planned (`add-appservice-bot-foundation`) |

Every action is pinned to a full commit SHA, with the version in a comment. Dependabot proposes the updates.

### Repository visibility

GitHub Pages needs a public repository (or a paid plan), and the site is public anyway. `pages.yml` therefore builds the site in a private repository but skips the deployment.

### Branch and OpenSpec workflow

Every change goes through a branch (`feat/<change-name>` or `fix/<change-name>`) and a pull request linked to its OpenSpec change. Nothing is pushed directly to `main`. See [`CONTRIBUTING.md`](../CONTRIBUTING.md#-change-workflow).

The **Main branch PR and CI policy** ruleset, the same as in `matrix-sdk-parent`, protects `main`:
- `main` cannot be deleted, force-pushed or recreated;
- the history stays linear;
- every change is merged through a pull request (no approval is required).

The repository admin role can bypass the ruleset. Keep this bypass for automated release preparation only.

> **Planned**: `add-appservice-bot-foundation` adds the *Build* checks as required status checks of this ruleset. *Build the project site* is not required, because `pages.yml` only runs when the site changes: a required check would block every other pull request.

## Release procedure

> **Planned**: the release workflows are created by `add-appservice-bot-foundation`.

Maven Central refuses artifacts with snapshot dependencies. The first release of the SDK therefore has to wait for the first release of `matrix-sdk-parent`. The `release` profile fails early when a snapshot dependency remains.

## Snapshots

> **Planned**: created by `add-appservice-bot-foundation`.

Snapshots of `main` are deployed to the GitHub Packages Maven registry `https://maven.pkg.github.com/fherbreteau/bot-sdk-parent`. Reading them needs a token with `read:packages`; see the [installation page](../bot-sdk-docs/docs/installation.md#use-the-published-snapshots).

## One-time setup

### GitHub

The repository is public. These settings are in place, aligned with `matrix-sdk-parent`:

| Setting | Where | Value |
|---|---|---|
| Ruleset *Main branch PR and CI policy* | Settings › Rules | See [Branch and OpenSpec workflow](#branch-and-openspec-workflow) |
| Pages | Settings › Pages | Source **GitHub Actions**; the `github-pages` environment only deploys from `main` |
| Workflow permissions | Settings › Actions › General | Read-only `GITHUB_TOKEN` by default; workflows cannot approve pull requests |
| Dependabot alerts and security updates | Settings › Code security | Enabled |
| Secret scanning and push protection | Settings › Code security | Enabled (stricter than `matrix-sdk-parent`, where they are off) |
| Private vulnerability reporting | Settings › Code security | Enabled; [`SECURITY.md`](../SECURITY.md) relies on it |
| Sign-off of web-based commits | Settings › General | Required |
| Delete head branches after merge | Settings › General | Enabled |
| Wiki | Settings › General | Disabled: the documentation lives in the repository |

Planned with `add-appservice-bot-foundation`:
- code scanning results from `security.yml`;
- the *Build* checks as required status checks;
- the `release` environment for the release workflows.

### Access to the `matrix-sdk-parent` snapshots

> **Planned**: needed once the Maven build exists.

The build reads `matrix-sdk-parent` snapshots from GitHub Packages. By default, the `GITHUB_TOKEN` of this repository cannot read the packages of another repository. Use one of these:
- in the package settings of `matrix-sdk-parent` (*Manage Actions access*), grant this repository read access;
- or add a `MATRIX_SDK_READ_TOKEN` secret holding a classic personal access token with the `read:packages` scope.

The exact secret and server id are documented here by `add-appservice-bot-foundation`.

### Secrets and variables

> **Planned**: added with the release workflows of `add-appservice-bot-foundation`, following the `vodozemac-java` and `matrix-sdk-parent` setup.

| Name | Kind | Used by | Content |
|---|---|---|---|
| `OSSRH_USERNAME` | secret | Release | Username of the Maven Central Portal user token |
| `OSSRH_TOKEN` | secret | Release | Password of the Maven Central Portal user token |
| `OSSRH_GPG_SECRET_KEY` | secret | Release | ASCII-armored private GPG key that signs the artifacts |
| `OSSRH_GPG_SECRET_KEY_PASSWORD` | secret | Release | Passphrase of that key |
| `RELEASE_TOKEN` | secret | Prepare Release | Fine-grained personal access token of a repository admin, with *Contents: read and write* |

### Maven Central

- The `io.github.fherbreteau` namespace is already verified on the Central Portal (used by `vodozemac-java`).
- Generate a user token on the Central Portal for `OSSRH_USERNAME` and `OSSRH_TOKEN`.
- Publish the public part of the GPG key on a key server, so that Central can check the signatures.
