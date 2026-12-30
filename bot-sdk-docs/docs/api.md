# API reference

The Javadoc of the latest release on Maven Central is published with this site, one page per module:

| Module | Javadoc |
|---|---|
| `bot-sdk-domain` | [apidocs/latest/bot-sdk-domain/](https://fherbreteau.github.io/bot-sdk-parent/apidocs/latest/bot-sdk-domain/) |
| `bot-sdk-application` | [apidocs/latest/bot-sdk-application/](https://fherbreteau.github.io/bot-sdk-parent/apidocs/latest/bot-sdk-application/) |
| `bot-sdk-adapter-matrix-client` | [apidocs/latest/bot-sdk-adapter-matrix-client/](https://fherbreteau.github.io/bot-sdk-parent/apidocs/latest/bot-sdk-adapter-matrix-client/) |
| `bot-sdk-adapter-appservice-web` | [apidocs/latest/bot-sdk-adapter-appservice-web/](https://fherbreteau.github.io/bot-sdk-parent/apidocs/latest/bot-sdk-adapter-appservice-web/) |
| `bot-sdk-adapter-store-memory` | [apidocs/latest/bot-sdk-adapter-store-memory/](https://fherbreteau.github.io/bot-sdk-parent/apidocs/latest/bot-sdk-adapter-store-memory/) |
| `bot-sdk-spring-boot-autoconfigure` | [apidocs/latest/bot-sdk-spring-boot-autoconfigure/](https://fherbreteau.github.io/bot-sdk-parent/apidocs/latest/bot-sdk-spring-boot-autoconfigure/) |

!!! info "No release yet"
    The SDK has not been released yet, so these links do not resolve. The Javadoc becomes available here with the first release on Maven Central. Until then, generate it locally from a checkout with `./mvnw javadoc:javadoc` once the Maven build exists (`add-appservice-bot-foundation`, see the [roadmap](roadmap.md)).

The Javadoc of the libraries the SDK builds on is published by their own projects:

- [`matrix-sdk-parent`](https://fherbreteau.github.io/matrix-sdk-parent/api/)
- [`vodozemac-java`](https://fherbreteau.github.io/vodozemac-java/api/)
