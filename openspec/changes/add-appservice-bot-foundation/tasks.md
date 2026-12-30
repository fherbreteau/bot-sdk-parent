# Tasks

## 1. Project scaffolding

- [ ] 1.1 Create branch `feat/add-appservice-bot-foundation` from an up-to-date `main` that already contains the merged `add-project-documentation` change (root files, `.gitignore`, `bot-sdk-docs/`, `docs/`); verify `git log` shows that merge and `git status` is clean
- [ ] 1.2 Add the Maven wrapper and root `pom.xml` (`io.github.fherbreteau:bot-sdk-parent`, `1.0.0-SNAPSHOT`, Java 25, Spring Boot 4 BOM import, `matrix-*` `1.0.0-SNAPSHOT` and `vodozemac-java` `1.0.0` in `dependencyManagement`, GitHub Packages repository for `matrix-sdk-parent`); verify `./mvnw -v` and `./mvnw validate` succeed with a `settings.xml` providing the read token
- [ ] 1.3 Create empty modules `bot-sdk-domain`, `bot-sdk-application`, `bot-sdk-adapter-matrix-client`, `bot-sdk-adapter-appservice-web`, `bot-sdk-adapter-store-memory`, `bot-sdk-spring-boot-autoconfigure`, `bot-sdk-spring-boot-starter`, `bot-sdk-bom`, `bot-sdk-sample`, `bot-sdk-integration-tests` with the dependencies of design D1; verify `./mvnw -q verify` builds all modules in order
- [ ] 1.4 Configure `maven-enforcer` (`requireJavaVersion [25,)`, dependency convergence), Spotless with the formatter copied from `matrix-sdk-parent/.vscode/java-formatter.xml`, JaCoCo 80% line coverage per published module, Surefire/Failsafe split, and mark sample and integration-test modules as not deployable; verify a misformatted file and a JDK < 25 both make `./mvnw verify` fail

## 2. CI, publication and architecture rules

- [ ] 2.1 Add ArchUnit rules in `bot-sdk-integration-tests` (no Spring/servlet/`matrix_client.core` in domain and application, no adapter-to-adapter dependency, domain independent of application); verify a deliberately forbidden import fails the build, then remove it
- [ ] 2.2 Add `.github/workflows/build.yml` (PR + main, JDK 25, `./mvnw verify` with Docker for Failsafe, `settings.xml` with token for `matrix-sdk-parent` packages), `security.yml` (same jobs as `matrix-sdk-parent`: repository visibility check, CodeQL for Java on JDK 25 when public, Trivy `CRITICAL,HIGH` with SARIF upload when public and log report when private, weekly schedule) and the `maven` ecosystem in the existing `dependabot.yml`, all actions pinned to full SHAs; verify with `actionlint` locally
- [ ] 2.3 Add `snapshot` profile (`distributionManagement` to `https://maven.pkg.github.com/fherbreteau/bot-sdk-parent`) and `snapshot.yml` workflow on main; verify `./mvnw -Psnapshot -DskipTests deploy -DaltDeploymentRepository=local::file:target/staging` produces only published modules
- [ ] 2.4 Add `release` profile (sources, javadoc, GPG, `central-publishing-maven-plugin`, enforcer `requireReleaseDeps`) and `prepare-release.yml` / `release.yml` modelled on `vodozemac-java`; verify `./mvnw -Prelease -Dgpg.skip validate` fails because of SNAPSHOT `matrix-*` dependencies with an explicit message
- [ ] 2.5 Document in `docs/ci-and-release.md` the new workflows (remove their "planned" marks) and the required repository setup (package read access to `matrix-sdk-parent` or `MATRIX_SDK_READ_TOKEN` secret, Central/GPG secrets), add the `maven` ecosystem to `.github/dependabot.yml`, and document the local `settings.xml` in `CONTRIBUTING.md` and `bot-sdk-docs/docs/installation.md`; verify the documented `settings.xml` snippet lets a clean checkout build and `mkdocs build --strict` passes
- [ ] 2.6 After the first green run of `build.yml` on the pull request, add its job names as required status checks (strict policy) of the existing *Main branch PR and CI policy* ruleset (`gh api` on `repos/fherbreteau/bot-sdk-parent/rulesets`), and update the ruleset paragraph and the settings table in `docs/ci-and-release.md`; verify with `gh api` that the ruleset lists the checks and that the pull request shows them as required

## 3. Domain: virtual users and events

- [ ] 3.1 Implement `Namespace` and `VirtualUserPolicy` (server-name check + full-id regex match, sender user recognition) with unit tests for matching, other server and sender cases (virtual-users spec)
- [ ] 3.2 Implement localpart validation and `UserId` construction from localpart, rejecting invalid or out-of-namespace localparts, with unit tests (virtual-users spec "Virtual user ids from localparts")
- [ ] 3.3 Implement `BotEvent` (wrapping `ClientEvent`), target computation from member `state_key` and `m.mentions.user_ids`, and own-event flags, with unit tests for each event-context scenario (event-handling spec "Event context")
- [ ] 3.4 Define domain exceptions (`HomeserverException`, `RateLimitedException`, `UserInUseException`, `NotAVirtualUserException`) with `toString` free of secrets; verify by unit tests and JaCoCo ≥ 80% on the domain module

## 4. State store

- [ ] 4.1 Define outbound ports `ProcessedTransactionStore` (`claim`, `release`) and `VirtualUserRegistry` (`isRegistered`, `markRegistered`) in the application module with Javadoc
- [ ] 4.2 Implement in-memory stores in `bot-sdk-adapter-store-memory` (bounded, insertion-ordered transaction ids with configurable capacity; concurrent set of registered users); verify unit tests for capacity eviction and concurrent `claim` of the same id (bot-state-store spec)

## 5. Configuration and registration file

- [ ] 5.1 Implement `@ConfigurationProperties("matrix.appservice")` and `matrix.bot.*` properties with masked token `toString`, plus a validator collecting all errors (missing values, equal tokens, invalid regex, invalid sender localpart); verify `ApplicationContextRunner` tests for each validation scenario (appservice-configuration spec)
- [ ] 5.2 Implement the registration YAML generator (stable key order, namespaces, `rate_limited`) and a round-trip test parsing the output back
- [ ] 5.3 Implement registration export at startup (`registration.output-path`) and export-only mode (no web server, no homeserver connection, exit 0) via `EnvironmentPostProcessor` + conditional runtime auto-configuration; verify context-runner tests that export-only creates no gateway bean and the file is written
- [ ] 5.4 Log the effective configuration at startup with masked tokens; verify a test capturing log output contains neither token
- [ ] 5.5 Document all properties and the registration export in `bot-sdk-docs/docs/guide/configuration.md` (added to the site navigation), including the example `application.yml` through a snippet of a file under test resources; verify the example binds without validation errors in a test and `mkdocs build --strict` passes

## 6. Homeserver gateway and virtual user registration

- [ ] 6.1 Define the `HomeserverGateway` outbound port (register, send event, send state, join, leave, invite, display name, avatar, each with acting `UserId` and optional timestamp)
- [ ] 6.2 Implement `bot-sdk-adapter-matrix-client`: build `ApplicationService` with explicit Jackson 3 codec and JDK transport, discovery off, closed on shutdown; map calls to `client(userId)`/`senderClient()` and translate `*MatrixException` to domain exceptions (`M_USER_IN_USE` → `UserInUseException`, rate limit → `RateLimitedException`); verify adapter tests against a stub HTTP server (status, errcode, `user_id` and `ts` query parameters)
- [ ] 6.3 Implement retry in `bot-sdk-adapter-matrix-client`: `HomeserverRetryPolicy` contract, `DefaultHomeserverRetryPolicy` (rate limit on every call, always waiting the full advertised `retryAfterMs` even above `maxDelay`, default delay when none is advertised; network errors, timeouts and HTTP 502/503/504 only on idempotent calls with exponential backoff capped at `maxDelay`; max attempts) and the `RetryingHomeserverGateway` decorator with an injectable `Sleeper`, reusing the transaction id on retried sends; verify adapter tests against the stub HTTP server for temporary and persistent rate limits, an advertised delay above `maxDelay` honoured in full (recorded sleep ≥ advertised delay), backoff capped at `maxDelay`, 504 then success on a send (event sent once), no retry of a join on network error, and domain exception once retries are exhausted (bot-messaging spec "Rate-limit handling", "Transient failure handling")
- [ ] 6.4 Wire the retry policy in autoconfigure (`@ConditionalOnMissingBean(HomeserverRetryPolicy.class)`, `matrix.bot.retry.*` properties, `enabled=false` installs a never-retry policy) and document retry configuration and replacement in `bot-sdk-docs/docs/guide/configuration.md`; verify `ApplicationContextRunner` tests that an application bean replaces the default and that disabled retries raise on the first rate limit (bot-messaging spec "Replaceable retry strategy")
- [ ] 6.5 Implement `VirtualUsers` use case (`resolve`, `ensureRegistered` with in-flight deduplication and registry short-circuit, `M_USER_IN_USE` as success, `provision` with optional profile), with no retry logic of its own; verify unit tests with a fake gateway for first action, later action, user-in-use, concurrent first actions (exactly one register call) and provisioning (virtual-users spec)
- [ ] 6.6 Verify handles for 10 000 virtual users are obtained without any gateway call and share one `ApplicationService` (unit test on the adapter counting transport requests)

## 7. Bot messaging

- [ ] 7.1 Implement `BotActions` / `Actor` (`as(UserId)`, `asSender()`, `sendText`, `sendNotice`, `reply`, `sendEvent`, `sendState`, `join`, `leave`, `invite`, `setDisplayName`, `setAvatarUrl`, optional timestamp) calling `ensureRegistered` before virtual-user actions, rejecting non-virtual users without I/O, and calling the gateway once per action (no retry in the application layer); verify unit tests with the fake gateway for every bot-messaging scenario except the retry ones, which are covered in 6.3 and 6.4
- [ ] 7.2 Document the messaging API with Javadoc and a `bot-sdk-docs/docs/guide/acting-as-users.md` guide added to the site navigation (including the note that rate limits and transient failures are retried by the SDK); verify Javadoc generation (`./mvnw javadoc:javadoc`) has no errors and `mkdocs build --strict` passes

## 8. Event dispatch and handlers

- [ ] 8.1 Define the bot SPI (`MatrixEventHandler`, `HandlerFilter` with types, rooms, targetedOnly, includeOwnEvents; `EventContext`) in the application module
- [ ] 8.2 Implement `EventDispatcher` (per-room serial chains on an injected executor, cross-room concurrency, filter evaluation, own-event skipping, per-handler try/catch logging, backlog warning) with unit tests for same-room order, cross-room concurrency, filters, echo prevention and failure isolation (event-handling spec)
- [ ] 8.3 Implement dispatcher lifecycle (stop accepting, drain within `matrix.bot.shutdown-timeout`) as `SmartLifecycle` in autoconfigure; verify a test where a running handler completes before context close returns
- [ ] 8.4 Implement `@MatrixEventHandler` annotation and its `BeanPostProcessor` (signature validation, `MethodHandle` adapter, `@Order` support) plus collection of interface handlers; verify context-runner tests for annotated and interface handlers and startup failure on an unsupported parameter
- [ ] 8.5 Document handlers in `bot-sdk-docs/docs/guide/event-handlers.md` added to the site navigation (both forms, filters, ordering, own events), with examples included as snippets from the sample module; verify the snippets resolve under `mkdocs build --strict` and the sample compiles

## 9. Transactions endpoint

- [ ] 9.1 Implement `ReceiveTransactionUseCase` (claim → build `BotEvent`s → enqueue → release on failure) with unit tests for duplicates, concurrent duplicates, store failure and dispatcher rejection (appservice-transactions spec)
- [ ] 9.2 Implement the `hs_token` interceptor on `/_matrix/app/**` (401 `M_UNAUTHORIZED`, 403 `M_FORBIDDEN`, constant-time compare) and Matrix-format error mapping; verify MockMvc tests for missing, wrong and valid tokens
- [ ] 9.3 Implement `PUT /_matrix/app/v1/transactions/{txnId}` decoding the body with the matrix `JsonCodec` (unknown event types kept raw, `400 M_BAD_JSON` on malformed body, `500 M_UNKNOWN` / `503` when not accepted), `POST /_matrix/app/v1/ping` and the `404 M_UNRECOGNIZED` catch-all; verify MockMvc tests for every scenario of the appservice-transactions spec
- [ ] 9.4 Wire the web adapter in autoconfigure and enable virtual threads by default; verify a `@SpringBootTest` with random port receives a transaction and invokes a test handler

## 10. Homeserver queries

- [ ] 10.1 Define `UserQueryStrategy` and `RoomAliasQueryStrategy` SPI with declining defaults, and implement `UserQueryUseCase` (namespace check, strategy, provisioning with profile, failures → not found) and `RoomAliasQueryUseCase`; verify unit tests for every appservice-queries scenario
- [ ] 10.2 Implement `GET /_matrix/app/v1/users/{userId}` and `GET /_matrix/app/v1/rooms/{roomAlias}` controllers (200 `{}` / 404 `M_NOT_FOUND`); verify MockMvc tests including the no-strategy default
- [ ] 10.3 Document query strategies in `bot-sdk-docs/docs/guide/queries.md` added to the site navigation, with the example strategy included as a snippet from the sample module; verify the snippet resolves under `mkdocs build --strict`

## 11. Starter, sample and end-to-end verification

- [ ] 11.1 Finalize `bot-sdk-spring-boot-starter` and `bot-sdk-bom`; verify a minimal application depending only on the starter starts in a `@SpringBootTest` (build-and-release spec "Starter and BOM")
- [ ] 11.2 Implement `bot-sdk-sample`: auto-join on invite for virtual users, reply to mentions as the mentioned virtual user, user query strategy accepting `@sim_*`, README with run instructions; verify it starts and exports its registration file in export-only mode
- [ ] 11.3 Create the Synapse Testcontainers harness in `bot-sdk-integration-tests` (registration generated by the SDK mounted into Synapse, host port exposure for the bot); verify Synapse starts and pings the bot successfully
- [ ] 11.4 Add end-to-end tests: invite then virtual user joins; mention gets a reply from the mentioned virtual user; user query provisions a user; retried transaction is not dispatched twice; 1 000 virtual users each send a message; verify all pass under `./mvnw verify`
- [ ] 11.5 Update the documentation to the implemented state: remove the "Planned" admonitions for delivered behavior (site pages, `bot-sdk-docs/docs/guide/index.md`), mark the foundation "done" in `bot-sdk-docs/docs/roadmap.md`, update the README module tree and status, move the foundation ADRs in `docs/architecture/` from `accepted` to `implemented` (adjusting them to any deviation), record the tested Synapse version in `docs/synapse-compatibility.md`, and add the `[Unreleased]` CHANGELOG entries; verify `mkdocs build --strict` passes and no delivered behavior is still marked planned
- [ ] 11.6 Run `./mvnw clean verify` from a clean checkout and confirm formatting, coverage gates, ArchUnit rules, unit and integration tests all pass

## Workflow follow-up

- Create the GitHub repository `fherbreteau/bot-sdk-parent`, push the branch and open a pull request linking this change (requires explicit confirmation before pushing).
- Configure package read access to `matrix-sdk-parent` and the Central/GPG secrets in the repository settings.
- Verify the implementation against this change (verify workflow) and resolve every critical issue.
- Archive the change after the verification passes and the pull request is merged.
- Propose the next change from the roadmap (`add-jdbc-state-store`).
