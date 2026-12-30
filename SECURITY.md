# Security Policy

## 🔒 Reporting Security Vulnerabilities

The Matrix Bot SDK runs bots that hold application-service tokens, which give them wide powers on a Matrix homeserver. We take security reports seriously and appreciate responsible disclosure.

## 📬 How to Report

**Please do NOT report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Report them privately through **GitHub Security Advisories**: open the repository's **Security** tab and choose **Report a vulnerability** (<https://github.com/fherbreteau/bot-sdk-parent/security/advisories/new>).

Please include:
- the affected version or commit;
- a description of the vulnerability and its impact;
- the steps to reproduce, or a proof of concept;
- any suggested fix.

Never include a real `as_token`, `hs_token` or access token in a report.

## 🛡️ Supported Versions

The project is **under development** and has no release yet.

| Version | Supported | Security updates |
|---------|-----------|------------------|
| `main` (`1.0.0-SNAPSHOT`) | ✅ Yes | ✅ Fixed on `main` |

Once releases exist, security fixes are provided for the latest minor version of the latest major version.

## 🕒 Response Process

1. **Acknowledgment**: you receive an acknowledgment within 3 business days.
2. **Assessment**: the report is assessed and its severity agreed with you within 7 days.
3. **Fix**: critical vulnerabilities are fixed as a priority; you are kept informed of progress.
4. **Disclosure**: a coordinated disclosure through a GitHub Security Advisory, crediting you unless you prefer otherwise.

## ⚠️ Security Responsibilities of a Bot Operator

> **Planned**: these recommendations apply to the features delivered by `add-appservice-bot-foundation`.

An application service is trusted by the homeserver for every user in its namespaces. Operators of a bot built with this SDK are responsible for the following.

### Protect the tokens

- The `as_token` lets anyone act as **any** user of the bot's namespaces. The `hs_token` lets anyone inject events into the bot.
- Store both as secrets: environment variables, a secret manager, or Kubernetes secrets. Never commit them to source control.
- Use long random values (at least 32 bytes of entropy) and **different** values for the two tokens. The SDK refuses to start when they are equal.
- Rotate the tokens if they may have leaked: update the registration file, restart the homeserver so that it reloads the registration, then restart the bot with the new tokens.
- The registration file contains both tokens. Protect it like a secret, and delete exported copies you no longer need.

### Restrict the application-service endpoint

- The `/_matrix/app/v1/` endpoints are meant for the homeserver only. Do not expose them on the public internet. Restrict them by network: private network, firewall rules, or a reverse proxy allow-list.
- Use TLS between the homeserver and the bot whenever they do not share a trusted private network.
- Do not expose other management endpoints, such as Spring Boot Actuator, on the same public interface.

### Keep namespaces tight

- Declare the narrowest user and alias namespace regexes possible, anchored to your server name, for example `@sim_.*:example.org`.
- Mark namespaces `exclusive: true` when the bot owns them, so that regular users cannot register colliding ids.

### Keep logs clean

- The SDK masks the tokens in its own logs. Do not log raw HTTP headers, registration files or configuration dumps in your bot code.
- Message contents of your users may be personal data: log them only when necessary, and only at debug level.

## 🔐 Dependencies

The SDK relies on [`matrix-sdk-parent`](https://github.com/fherbreteau/matrix-sdk-parent) for homeserver communication and, from the end-to-end encryption changes onwards, on [`vodozemac-java`](https://github.com/fherbreteau/vodozemac-java) for cryptography. Vulnerabilities in those libraries should be reported to their own projects; we update to fixed versions as soon as they are available.

## 🤝 Responsible Disclosure

Please give us reasonable time to fix a vulnerability before any public disclosure, and do not access or modify data that is not yours while investigating.

## 🙏 Acknowledgments

Thank you to everyone who helps keep this project and its users secure.
