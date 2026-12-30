# Configuration and registration file

Status: **accepted**, not implemented. Decided in [`add-appservice-bot-foundation`](../../openspec/changes/add-appservice-bot-foundation/design.md), decision D9.

## Context

The application service is declared to the homeserver with a registration file. That file contains the tokens, the URL and the namespaces, and the bot needs the same values. Keeping two copies by hand leads to mismatches, and the tokens must never leak into logs.

## Decision

- **Properties** under `matrix.appservice`:
  - `homeserver-url`, `server-name`, `id`, `url`, `as-token`, `hs-token`, `sender-localpart`, `rate-limited`;
  - `namespaces.users`, `namespaces.aliases` and `namespaces.rooms`, each a list of `regex` and `exclusive` entries;
  - `registration.output-path`, `registration.export-only`.
- **Runtime tuning** under `matrix.bot`: `shutdown-timeout`, `retry.*` (see [homeserver-retry.md](homeserver-retry.md)) and `store.memory.transaction-capacity`.
- **Validation at startup**: a validator collects every problem and fails startup with one message that lists them all. It checks for:
  - a missing required value;
  - identical `as_token` and `hs_token`;
  - an invalid regex;
  - an invalid sender localpart.
- **Secrets**: the tokens are masked in `toString()` and in the effective configuration logged at startup.
- **Registration file**: generated from the properties in the registration format of the specification, with stable key order. It is written with SnakeYAML, which Spring Boot already brings.
  - With `registration.output-path`, the file is written at startup.
  - With `registration.export-only=true`, the web server and the homeserver connection are not created. An `EnvironmentPostProcessor` sets `spring.main.web-application-type=none`, and the runtime auto-configurations are conditional. The file is written and the application exits with status 0.

## Alternatives

- **Reading the registration file as the configuration source**: rejected. The file format is the homeserver's, and it cannot carry the bot's other settings.
- **Generating the file with a separate tool**: rejected. The bot already has the values and the validation, so an export-only mode of the same application is simpler.

## Consequences

- One source of truth for the tokens and namespaces.
- Exported registration files contain the tokens and must be protected (see [`SECURITY.md`](../../SECURITY.md)).

## Sources

- [Application Service API: registration](https://spec.matrix.org/latest/application-service-api/#registration)
