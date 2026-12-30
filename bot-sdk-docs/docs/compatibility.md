# Compatibility

!!! warning "Planned"
    These are the targets of `add-appservice-bot-foundation`. Nothing has been built or tested yet — see the [roadmap](roadmap.md).

## Java

Java **25** or later. `vodozemac-java` is compiled for Java 25, and the SDK uses virtual threads to handle many virtual users concurrently.

## Spring Boot

Spring Boot **4.x**, with Spring MVC on the servlet stack. Virtual threads are enabled by default. The reactive stack (WebFlux) is not supported.

## Matrix libraries

| Library | Version | Role |
|---|---|---|
| [`matrix-sdk-parent`](https://github.com/fherbreteau/matrix-sdk-parent) | `1.0.0-SNAPSHOT` (no release yet) | Client-Server API, application-service identity assertion |
| [`vodozemac-java`](https://github.com/fherbreteau/vodozemac-java) | `1.0.0` | Cryptography (end-to-end encryption steps of the roadmap) |

The [BOM](installation.md#add-the-starter) aligns these versions.

## Homeservers

The SDK targets homeservers implementing the [Application Service API](https://spec.matrix.org/latest/application-service-api/). It inherits the minimum Client-Server API version of `matrix-sdk-parent`, which is **v1.10**. It also relies on these features of the specification:

| Feature | Specification version | Used for |
|---|---|---|
| `Authorization: Bearer` header for `hs_token` | v1.4 | Authenticating the homeserver |
| Ping (`POST /_matrix/client/v1/appservice/{appserviceId}/ping`) | v1.7 | Checking connectivity |
| `device_id` identity assertion and application-service device management | v1.17 | End-to-end encryption steps |

The end-to-end encryption steps also need the application-service extensions **MSC2409** and **MSC3202**, which are experimental in Synapse and must be enabled explicitly.

[Synapse](https://github.com/element-hq/synapse) is the reference homeserver for the integration tests. The tested versions and the required settings are maintained in [`docs/synapse-compatibility.md`](https://github.com/fherbreteau/bot-sdk-parent/blob/main/docs/synapse-compatibility.md). No combination has been tested yet.

Other homeservers are expected to work for the features of the specification, but they are not tested.
