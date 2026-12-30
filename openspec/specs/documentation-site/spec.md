# documentation-site Specification

## Purpose

Defines how the user documentation site is built, checked and published, so that it is always reachable, free of broken links, and accompanied by the API reference of the latest release.

## Requirements

### Requirement: Site structure
The user documentation site SHALL provide, from its navigation, the pages Home, Installation, Architecture, Roadmap, Compatibility and API reference, and a "User guide" section that feature changes extend.

#### Scenario: Visitor browses the site
- **WHEN** a visitor opens the site home page
- **THEN** the navigation gives access to every listed page

### Requirement: Strict build
Building the site SHALL fail on broken internal links, missing navigation targets, or missing included files.

#### Scenario: Broken link
- **WHEN** a page links to a page that does not exist
- **THEN** the site build fails and names the page and the link

### Requirement: Pull request verification
Every pull request that changes the site sources or the site workflow SHALL run the strict site build without deploying.

#### Scenario: Pull request with a broken link
- **WHEN** a pull request introduces a broken link in the site
- **THEN** the pull request check fails and nothing is deployed

### Requirement: Publication
The site SHALL be deployed to GitHub Pages at `https://fherbreteau.github.io/bot-sdk-parent/` on each push to `main` that changes the site, after each successful release, and on manual request. It SHALL NOT be deployed while the repository is private.

#### Scenario: Site change merged
- **WHEN** a change to the site is merged into `main` of the public repository
- **THEN** the updated site is deployed

#### Scenario: Private repository
- **WHEN** the workflow runs in a private repository
- **THEN** the site is built but the deployment is skipped

### Requirement: API reference of the latest release
The published site SHALL serve, under `/apidocs/latest/<module>/`, the Javadoc of the latest Maven Central release of each published module, and the API reference page SHALL link to it. When no release exists, deployment SHALL still succeed and the API reference page SHALL say that the Javadoc becomes available with the first release.

#### Scenario: No release yet
- **WHEN** the site is deployed before any release
- **THEN** the deployment succeeds without Javadoc and the API reference page explains why

#### Scenario: After a release
- **WHEN** a release has been published to Maven Central
- **THEN** the next deployment serves that release's Javadoc under `/apidocs/latest/`

### Requirement: Local preview
Contributors SHALL be able to preview the site locally with pinned tool versions identical to the CI ones.

#### Scenario: Contributor previews a page
- **WHEN** a contributor installs the pinned requirements and starts the preview server as documented
- **THEN** the site is served locally and reloads on change
