# Security Policy

## Reporting a Vulnerability

If you discover or suspect a security vulnerability in `n8n-nodes-bdp`, report it
through the Schneider Electric vulnerability reporting portal:

> **https://www.se.com/ww/en/work/support/cybersecurity/report-a-vulnerability.jsp**

Do **not** open a public GitHub issue, pull request or discussion for a security
vulnerability. Use the portal above to establish secure communication with the
Schneider Electric Product Security Incident Response Team (PSIRT).

## What to Include

When reporting, please provide:

- A description of the vulnerability and its potential impact.
- Steps to reproduce or a proof of concept (if available).
- The affected part of the node: a resource and operation (for example Dataset →
  Update), a credential type, or shared code such as the request transport.
- The versions involved: `n8n-nodes-bdp` and n8n.
- The BDP environment (UAT or production) and the approximate time of the observation.

Do **not** include real credentials, tokens, client secrets, SAS tokens or customer data
in a report. Redact them first.

## Response

Schneider Electric PSIRT will acknowledge your report and work with you to understand and
address the issue. For details on Schneider Electric's vulnerability handling process, see:

- [Schneider Electric Cybersecurity Support](https://www.se.com/ww/en/work/support/cybersecurity/overview.jsp)
- [Security Notifications](https://www.se.com/ww/en/work/support/cybersecurity/security-notifications.jsp)

## Supported Versions

This package is pre-1.0. Security fixes are made to the latest published version only.
Update to the latest release before reporting, and before assuming an issue is still
present.

## Credentials

The node uses two credential types. Both are bearer credentials: anything holding one is
you, and there is no second factor.

| Credential | Contains | Grants |
| --- | --- | --- |
| **BDP Community OAuth2 API** | Tenant ID, client ID, client secret, scope | REST and GraphQL access, as the application the client belongs to |
| **BDP Telemetry Ingress API** | Device ID and SAS token | Write access to ingest telemetry under that data source |

How the node and this repository handle them:

- **Credentials live in n8n's credential store**, never in workflow parameters, node
  fields or exported workflow JSON. Do not paste a bearer token into a workflow.
- **No credential in any file in this repository.** `.env` is excluded by `.gitignore`.
  The example workflows are synthetic and contain no credentials.
- **Credentials stay out of errors and logs.** Failures are reported from the HTTP
  status only. Request bodies, tokens and secrets are never included in an error message.
- **The target host cannot be redirected.** The Telemetry Ingress hosts are fixed in the
  node, so a credential cannot point it at another host.
- **TLS is always on.** Never disable certificate validation to work around a proxy.

Practices to follow when you use the node:

- **Use one credential per application or workflow set**, so one can be rotated without
  stopping the others.
- **Treat a SAS token as short-lived.** Generate it with a lifetime that suits the
  workflow and replace it when it expires.
- **Give the application the least access it needs.** Use a read-only BDP application
  for workflows that never write.
- **Report a leak rather than rotating quietly.** If a credential reaches a public
  repository, a ticket, a chat log or an exported workflow, tell your Schneider Electric
  representative. The credential identifies a consumer or data source, and the platform
  side needs revoking too.

## Write Operations

Most operations only read data. A few can change BDP data, and **Set On Demand** and
**Run On Demand** send commands to physical equipment. These cannot be undone.

- Writes go through a separate, allow-listed code path. A request that is not on the
  allow-list is refused, and a test fails if any operation sends a request it should not.
- Writes are not retried unless the repeat is harmless.
- Test write operations on designated test data or equipment before using them in
  production.

See [docs/operations.md](docs/operations.md#write-operations) for the full list.

## Responsibility for Your Workflows

This package is provided under the [MIT License](LICENSE.md). Workflows you build with it
are not covered by Schneider Electric's security response process. As the author you are
responsible for:

- Securing your n8n instance and who can read its credentials and execution data.
- Keeping n8n and this package up to date.
- Validating data received from BDP before acting on it, and your own data before sending it.
- Testing workflows that write or send commands before running them in production.

Dependency vulnerabilities in this package are tracked with Dependabot.
