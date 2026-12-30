# Design

## Context

The repository is empty apart from OpenSpec. The two libraries this SDK builds on are local siblings and set hard constraints:

- **`matrix-sdk-parent`** (`io.github.fherbreteau:*:1.0.0-SNAPSHOT`, Java 21+, no release yet, snapshots on GitHub Packages).
  - `MatrixClientFactory.factory(uri).applicationService(asToken)` returns an `ApplicationService`, which exposes `senderClient()`, `client(UserId)`, `client(UserId, DeviceId)`, `registerUser(localpart)`, `ping(...)` and `publishRoom(...)`.
  - Clients are created without I/O and share one transport and codec. The API is blocking and designed for virtual threads.
  - `JsonCodec` and `Transport` are SPIs resolved by `ServiceLoader`. Having zero or several implementations on the classpath is an error unless one is set explicitly.
  - `matrix-model` has no dependencies and carries identifiers (`UserId`, `RoomId`, …), `ClientEvent`, typed `EventContent` and `UnknownEventContent`.
  - The homeserver-to-AS side is explicitly left to this project.
  - Rate limits surface as `RateLimitMatrixException` (with `retryAfterMs()`) and network failures as `TransportMatrixException`, with no automatic retry.
- **`vodozemac-java`** (`io.github.fherbreteau:vodozemac-java:1.0.0`, **Java 25**, JNI, Maven Central). This change does not use it; it only forces the Java 25 baseline and appears in the BOM.
- Conventions copied from both projects:
  - All content is in English.
  - Spotless formatting, JaCoCo at 80% or more, JUnit Jupiter and AssertJ.
  - Hand-written test doubles rather than Mockito.
  - Testcontainers with Synapse.
  - GitHub Actions pinned to SHAs; Central releases through `prepare-release.yml` then `release.yml`.

## Goals / Non-Goals

**Goals:**
- Keep the domain and application layers framework-free and testable with plain JUnit, and enforce this with architecture tests.
- Make the Spring layer thin: auto-configuration only wires adapters to ports.
- Support thousands of virtual users with one connection pool and no per-user threads at rest.

**Non-Goals:**
- No `/sync` loop. Events come only through transactions.
- No room state cache or membership tracking. A future change may add one.
- No E2EE, JDBC store, metrics or multi-instance deployment: one bot instance per registration (see proposal roadmap).
- No legacy unprefixed AS paths (`/transactions/{txnId}`) and no `access_token` query-parameter authentication. Both are deprecated in the spec, and current Synapse no longer uses them.

## Decisions

### D1. Module layout and dependency direction

Base package: `io.github.fherbreteau.matrix_bot`, in the style of `io.github.fherbreteau.matrix_client`. Each module is a Maven artifact named `bot-sdk-<name>`:

| Module | Layer | Depends on |
|---|---|---|
| `bot-sdk-domain` | Domain: `VirtualUserPolicy` (namespaces), `BotEvent`, targeting rules, `Transaction`, domain exceptions | `matrix-model` |
| `bot-sdk-application` | Use cases, inbound ports, outbound ports, bot SPI (handler interface, query strategies) | domain |
| `bot-sdk-adapter-matrix-client` | Outbound: `HomeserverGateway` on top of `ApplicationService` | application, `matrix-core`, `matrix-http-jdk`, `matrix-json-jackson3` |
| `bot-sdk-adapter-appservice-web` | Inbound: Spring MVC controllers for `/_matrix/app/v1/**`, `hs_token` interceptor, error mapping | application, `spring-webmvc`, `matrix-core` (`JsonCodec` only) |
| `bot-sdk-adapter-store-memory` | Outbound: in-memory stores | application |
| `bot-sdk-spring-boot-autoconfigure` | `@ConfigurationProperties`, validation, registration export, `@MatrixEventHandler` processing, wiring | all adapters (optional), Spring Boot |
| `bot-sdk-spring-boot-starter` | Dependency aggregate (no code) | autoconfigure and adapters |
| `bot-sdk-bom` | Version alignment, including `matrix-*` and `vodozemac-java` | — |
| `bot-sdk-sample` | Echo/puppet sample bot (not published) | starter |
| `bot-sdk-integration-tests` | Synapse Testcontainers tests and ArchUnit rules (not published) | starter, sample |

**Why `matrix-model` is in the domain (shared kernel)**: it is a dependency-free set of records that describes the protocol. Copying it into our own model would mean mapping every event type and losing typed content, for no gain in isolation. `matrix-core` (transport, auth, codec SPIs) stays out of the core. *Alternative rejected*: our own event model in the domain, which means a lot of mapping and two models that drift apart.

The domain and application modules are kept separate rather than merged into one `core` module. Merging was considered, but the split makes the "no use-case code in the domain" rule checkable by ArchUnit and is cheap.

### D2. Ports

- **Inbound (driving)**:
  - `ReceiveTransactionUseCase.receive(txnId, List<ClientEvent>)`
  - `UserQueryUseCase.exists(UserId)`
  - `RoomAliasQueryUseCase.exists(RoomAlias)`
  - `VirtualUsers` (`resolve(localpart)`, `provision(localpart, Profile)`)
  - `BotActions` (`as(UserId)` / `asSender()` returning an `Actor` with `sendText`, `sendNotice`, `reply`, `sendEvent`, `sendState`, `join`, `leave`, `invite`, `setDisplayName`, `setAvatarUrl`)
- **Outbound (driven)**:
  - `HomeserverGateway`: register, send, state, membership and profile calls, each taking the acting `UserId`
  - `ProcessedTransactionStore`: `claim(txnId)` returns true or false, `release(txnId)`
  - `VirtualUserRegistry`: `isRegistered`, `markRegistered`
- **Bot SPI (implemented by bot code)**:
  - `MatrixEventHandler { HandlerFilter filter(); void handle(BotEvent, EventContext); }`
  - `UserQueryStrategy`, `RoomAliasQueryStrategy`, each with a default implementation that declines

The gateway throws domain exceptions (`HomeserverException(status, errcode, message)`, `RateLimitedException(retryAfter)`, `UserInUseException`). The matrix-client adapter translates `*MatrixException` into them, so the application layer never sees `matrix-core` types.

The application layer calls each gateway method **once** and contains no retry logic. The default gateway already retries rate limits and transient failures (D8). A `RateLimitedException` or `HomeserverException` reaching the application means that the retries are exhausted or that the failure is not retryable.

### D3. Transaction processing: claim, enqueue, acknowledge

`ReceiveTransactionUseCase` works as follows:
1. `claim(txnId)`. If the id is already claimed, return success; that covers duplicates and concurrent retries.
2. Wrap each event in a `BotEvent`, computing targets and own-event flags (D6).
3. Enqueue the events on the dispatcher.
4. Return. The controller then answers `200 {}`.

If step 2 or 3 throws, for example because the dispatcher is shutting down, `release(txnId)` is called and the controller answers `503`/`500`, so the homeserver retries.

**Delivery semantics**: at most once per running instance. Once acknowledged, queued events are lost if the process crashes. *Alternative rejected*: acknowledge only after every handler has finished (at least once). Synapse sends transactions one after another, so a slow handler would stall all traffic for the AS, and handler failures would have to be retried by the homeserver. A durable "ack after persist" mode can come with the JDBC store change without changing the ports.

### D4. Dispatcher: per-room serial order on virtual threads

`EventDispatcher` lives in the application layer, in pure Java, with an injected `Executor`:
- It keeps one tail `CompletableFuture` per room in a `ConcurrentHashMap<RoomId, CompletableFuture<Void>>`.
- Each new event for a room chains on that room's tail, and the entry is removed when the chain is idle.
- Different rooms run in parallel.
- Within one event, the matching handlers run sequentially. This keeps per-room ordering simple; running handlers in parallel was considered and rejected for this reason.
- Each handler call is wrapped in try/catch, and failures are logged with the event id and handler name.

The executor is `Executors.newVirtualThreadPerTaskExecutor()`, created by the auto-configuration.

Shutdown uses `SmartLifecycle`: stop accepting events (`503` for new transactions), then wait on all room tails up to `matrix.bot.shutdown-timeout` (default 30 s).

### D5. Web adapter

- Controllers serve `PUT /_matrix/app/v1/transactions/{txnId}`, `POST /_matrix/app/v1/ping`, `GET /_matrix/app/v1/users/{userId}` and `GET /_matrix/app/v1/rooms/{roomAlias}`.
- A catch-all mapping on `/_matrix/app/v1/**` returns `404 M_UNRECOGNIZED`.
- The `hs_token` is checked by a `HandlerInterceptor` registered for `/_matrix/app/**` only, using `MessageDigest.isEqual` on UTF-8 bytes for a constant-time comparison.
- Request bodies are read as `byte[]` and decoded with matrix-sdk's `JsonCodec`, not Spring's message converters. The SDK's event registry, typed content and unknown-event handling are therefore exactly those of the client side, and our Jackson setup cannot clash with the application's.
- Error bodies use the Matrix format `{"errcode","error"}`.
- The bot's own HTTP endpoints are left untouched.

### D6. Targeting and own-event rules (domain)

`BotEvent.targets` is the set of virtual users found in:
- the `state_key` of `m.room.member` events;
- `content["m.mentions"].user_ids` of any event.

`sentByVirtualUser` and `sentBySender` come from `VirtualUserPolicy`. These are pure functions, unit-tested in the domain.

### D7. Virtual users and registration

- `VirtualUserPolicy` compiles the namespace regexes once and matches the full user id after checking the server name.
- `VirtualUsers` resolves a localpart, validates it against the spec's localpart grammar and the namespaces, and returns a `UserId`.
- Registration is deduplicated by an in-flight `ConcurrentHashMap<UserId, CompletableFuture<Void>>`. Then:
  - `VirtualUserRegistry.isRegistered` short-circuits;
  - `UserInUseException` counts as success;
  - the result is stored with `markRegistered`.
- Every `Actor` method on a virtual user calls `ensureRegistered` first. The sender user is never registered.

### D8. Retry in the Matrix client adapter

Retries are an infrastructure concern of the homeserver connection, so they live in `bot-sdk-adapter-matrix-client`, not in the application layer or in bot code.

- **Contract**: `HomeserverRetryPolicy`, defined in the adapter module. Given the call kind (idempotent or not), the attempt number and the failure, it returns either "retry after a delay" or "give up".
- **Default**: `DefaultHomeserverRetryPolicy(maxAttempts=5, defaultDelay=1s, maxDelay=30s)`.
  - On `RateLimitMatrixException` (`M_LIMIT_EXCEEDED`, HTTP 429), it retries any call. When the homeserver advertises `retryAfterMs()`, that delay is **always honoured in full, never shortened or capped**, even when it exceeds `maxDelay`: retrying earlier would only be rate limited again. Without an advertised delay, it waits for the default delay.
  - `maxDelay` caps only the delays the policy computes itself (the default delay and the exponential backoff), never a delay advertised by the homeserver.
  - On `TransportMatrixException` (network error or timeout) or a `ResponseMatrixException` with HTTP 502, 503 or 504, it retries only idempotent calls, with exponential backoff starting at the default delay. Idempotent calls are the event and state `PUT`s with a transaction id and the profile `PUT`s.
  - Other failures are never retried.
- **Mechanism**: `RetryingHomeserverGateway` decorates `MatrixHomeserverGateway`. It runs the policy around each call, catching `matrix-core` exceptions **before** they are translated into domain exceptions, so the policy sees the original errcode, HTTP status and retry delay. Sleeping uses an injectable `Sleeper`, which tests replace and which is cheap on virtual threads. Each retried send reuses the same transaction id, so a retry cannot duplicate an event.
- **Replacement**: the auto-configuration declares the default policy with `@ConditionalOnMissingBean(HomeserverRetryPolicy.class)`, so an application bean of that type replaces it. `matrix.bot.retry.enabled=false` installs a policy that never retries. A bot that wants full control can also replace the whole `HomeserverGateway` bean.

*Alternative rejected*: a `RetryPolicy` in the application layer wrapping each call in `BotActions`. Every use case (actions, registration, query provisioning) would have had to apply it, and the application would only see the translated domain exceptions, losing the HTTP details.

*Alternative rejected*: retrying in a custom matrix-sdk `Transport`. That level does not know which calls are idempotent, and the retry would be invisible to the bot's configuration.

### D9. Configuration and registration export

`@ConfigurationProperties("matrix.appservice")` binds the following properties:
- `homeserver-url`, `server-name`, `id`, `url`, `as-token`, `hs-token`, `sender-localpart`, `rate-limited`
- `namespaces.users|aliases|rooms[]` (each with `regex` and `exclusive`)
- `registration.output-path`, `registration.export-only`

A dedicated validator collects every error and throws one `BindValidationException`-style failure whose message lists them all. The `toString()` of the tokens is masked.

Bot runtime tuning lives under `matrix.bot.*`:

- `shutdown-timeout`;
- `retry.enabled` (default `true`), `retry.max-attempts`, `retry.default-delay` and `retry.max-delay` (cap of computed backoff delays only; an advertised `retry_after_ms` is never capped), used by the adapter's default retry policy (D8);
- `store.memory.transaction-capacity` (default 10 000).

The registration YAML is written with SnakeYAML, which Spring Boot already brings, through an ordered map so the keys come out in a stable order.

**Export-only mode**: an `EnvironmentPostProcessor` sets `spring.main.web-application-type=none` when `export-only=true`. The runtime auto-configurations are `@ConditionalOnProperty(export-only=false)`, so no homeserver connection is made. An `ApplicationRunner` writes the file, and the application then exits with status 0.

### D10. Matrix client adapter wiring

The adapter builds `MatrixClientFactory.factory(homeserverUrl).jsonCodec(<jackson3 codec>).transport(<jdk transport>).discover(false).applicationService(asToken)`:
- The codec and transport are set explicitly, so another implementation on the bot's classpath cannot break `ServiceLoader` resolution.
- Discovery is off because the AS connects to a known internal URL.

The bean is `destroyMethod = "close"`. The adapter maps every gateway call to `appService.client(userId)` (or `senderClient()`) followed by the matching `RoomManagement`/`ProfileManagement` call, using the `Instant` overloads for timestamp massaging.

### D11. `@MatrixEventHandler` annotation

```java
@MatrixEventHandler(types = "m.room.message", rooms = {}, targetedOnly = true, includeOwnEvents = false)
void onMessage(BotEvent event, EventContext ctx) { ... }
```

A `BeanPostProcessor` in the autoconfigure module scans beans and validates their signatures, so that startup fails on an unsupported parameter. It adapts each method into a `MatrixEventHandler` using a `MethodHandle`. Interface handlers are plain beans of type `MatrixEventHandler`. Both kinds are collected into the dispatcher's handler list in `@Order` order.

### D12. Build, CI and publication

- Root `pom.xml` with these plugins:
  - `maven-enforcer` (`requireJavaVersion [25,)`, dependency convergence)
  - `spotless` (Eclipse formatter file copied from matrix-sdk-parent `.vscode/java-formatter.xml`, so the projects share one style)
  - `jacoco` (line coverage of 0.80 or more per published module)
  - `maven-surefire` / `maven-failsafe`
  - `central-publishing-maven-plugin` and GPG in a `release` profile
  - GitHub Packages `distributionManagement` in a `snapshot` profile
- The Spring Boot 4 BOM is imported in `dependencyManagement` rather than using `spring-boot-starter-parent` as parent, which keeps our own parent and BOM clean for consumers.
- Repositories: `https://maven.pkg.github.com/fherbreteau/matrix-sdk-parent` with snapshots enabled. Credentials come from `settings.xml` (server id `github-matrix-sdk`): `GITHUB_TOKEN` in CI, a personal token locally.
- Workflows, all with SHA-pinned actions:
  - `build.yml`: PR and main, JDK 25, `./mvnw verify`, including failsafe with Docker
  - `snapshot.yml`: main, deploy with `-Psnapshot`
  - `prepare-release.yml` and `release.yml`: tag, then Central
  - `security.yml`: the same jobs as `matrix-sdk-parent` (visibility check, CodeQL for Java when public, Trivy dependency scan with SARIF upload when public)
  - the *Build* jobs become required status checks of the *Main branch PR and CI policy* ruleset, which already protects `main` (see `docs/ci-and-release.md`)
  - Dependabot
- ArchUnit rules live in `bot-sdk-integration-tests`, which sees every module's classes. They cover: no Spring/servlet/`matrix_client.core` in the domain or application; no adapter-to-adapter dependencies; the domain does not depend on the application.

### D13. Testing strategy

- **Domain and application**: plain JUnit and AssertJ with hand-written fakes (`FakeHomeserverGateway`, `ManualExecutor`) for ordering, dedupe and targeting.
- **Matrix client adapter**: tests against a stub HTTP server answering 429, then 504, then 200. They check the retry delays (with a recording `Sleeper`), that the transaction id is reused, that a non-idempotent call is not retried on 504, and that the domain exception appears once retries are exhausted.
- **Web adapter**: `@WebMvcTest`-style tests for status codes and errcodes.
- **Autoconfigure**: `ApplicationContextRunner` tests for validation, conditional beans, export-only mode and annotation validation.
- **Integration**: Synapse in Testcontainers, configured with a registration file generated by the SDK. The homeserver reaches the bot through `Testcontainers.exposeHostPorts` / `host.testcontainers.internal`. Scenarios:
  - invite, then a virtual user joins;
  - a mention gets a reply;
  - a user query creates a user;
  - a transaction retry is deduplicated;
  - 1 000 virtual users send a message each.

## Risks / Trade-offs

- **[Reading GitHub Packages snapshots of another repository]** By default `GITHUB_TOKEN` cannot read packages of `matrix-sdk-parent`. → Grant this repository read access in the `matrix-sdk-parent` package settings ("Manage Actions access"), or use a `MATRIX_SDK_READ_TOKEN` secret (classic PAT with `read:packages`). This is documented in the README.
- **[Central forbids SNAPSHOT dependencies]** A Central release of the bot SDK is impossible until `matrix-sdk-parent` 1.0.0 is released. → The release workflow fails fast on SNAPSHOT dependencies (enforcer `requireReleaseDeps` in the `release` profile). The first bot-sdk release is scheduled after the matrix-sdk release.
- **[At-most-once delivery after ack]** A crash loses events that are queued but not yet handled. → Documented. A durable mode is planned with the JDBC store.
- **[In-memory transaction history]** After a restart, a transaction the homeserver re-sends is dispatched again. → Rare: Synapse only re-sends transactions it never got a `200` for. JDBC store in the roadmap.
- **[Per-room ordering only]** Events of different rooms may be handled out of global order. → Matches Matrix semantics: there is no global order across rooms.
- **[Unbounded per-room queue]** A stuck handler grows its room's backlog. → The backlog is logged per room above a threshold. Back-pressure (answering `503` above a global limit) is a later improvement.
- **[Long advertised rate-limit delay]** Because `retry_after_ms` is always honoured, a homeserver advertising a long delay blocks the calling virtual thread for that long, which delays that room's later events (per-room ordering). → The wait occupies only a virtual thread and the rate limit is logged with its delay. A bot that prefers to fail fast replaces `HomeserverRetryPolicy`, or disables retries.
- **[Single instance]** Two bot instances on one registration would split transactions and lose idempotency. → Documented as unsupported in this change.

## Migration Plan

Greenfield: no migration. Rollout steps:
1. Create the GitHub repository `fherbreteau/bot-sdk-parent`.
2. Configure package access to `matrix-sdk-parent`.
3. Add the Central and GPG secrets, copied from the `vodozemac-java` setup.

## Open Questions

- Which Synapse image tag to pin for integration tests. Align with the one used by `matrix-sdk-parent`'s `docs/synapse-compatibility.md`.
- The exact Spring Boot 4.x minor to target. Pick the latest GA at implementation time.
