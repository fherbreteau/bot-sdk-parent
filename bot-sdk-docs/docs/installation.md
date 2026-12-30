# Installation

!!! warning "Planned"
    The SDK artifacts are delivered by `add-appservice-bot-foundation` — see the [roadmap](roadmap.md). Nothing can be installed yet.

## Requirements

| Requirement | Version |
|---|---|
| Java | 25 or later. `vodozemac-java` needs Java 25. |
| Spring Boot | 4.x |
| Homeserver | Implements the Matrix Application Service API. See [Compatibility](compatibility.md). |

The bot must be reachable over HTTP by the homeserver, which pushes events to it.

## Add the starter

The starter brings the auto-configuration and the default adapters. Import the BOM to align the versions of all SDK modules and of the Matrix libraries:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.github.fherbreteau</groupId>
      <artifactId>bot-sdk-bom</artifactId>
      <version>1.0.0-SNAPSHOT</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>io.github.fherbreteau</groupId>
    <artifactId>bot-sdk-spring-boot-starter</artifactId>
  </dependency>
</dependencies>
```

## Use the published snapshots

Releases will be published to Maven Central, which serves them without any configuration. The first release has to wait for a release of `matrix-sdk-parent`, because Maven Central does not accept snapshot dependencies.

Until then, the SDK and `matrix-sdk-parent` are only available as snapshots on GitHub Packages, which require authentication even for reading:

1. Create a GitHub personal access token (classic) with the `read:packages` scope.
2. Declare it in `~/.m2/settings.xml`, with one `<server>` entry per repository:

    ```xml
    <settings>
      <servers>
        <server>
          <id>github-bot-sdk</id>
          <username>YOUR_GITHUB_LOGIN</username>
          <password>YOUR_TOKEN</password>
        </server>
        <server>
          <id>github-matrix-sdk</id>
          <username>YOUR_GITHUB_LOGIN</username>
          <password>YOUR_TOKEN</password>
        </server>
      </servers>
    </settings>
    ```

3. Add the repositories to your project's `pom.xml`, with the same ids:

    ```xml
    <repositories>
      <repository>
        <id>github-bot-sdk</id>
        <url>https://maven.pkg.github.com/fherbreteau/bot-sdk-parent</url>
        <snapshots><enabled>true</enabled></snapshots>
      </repository>
      <repository>
        <id>github-matrix-sdk</id>
        <url>https://maven.pkg.github.com/fherbreteau/matrix-sdk-parent</url>
        <snapshots><enabled>true</enabled></snapshots>
      </repository>
    </repositories>
    ```

Never commit the token: keep it in `settings.xml` or in an environment variable.

## Next steps

Configure the application service and write your first handler in the [user guide](guide/index.md).
