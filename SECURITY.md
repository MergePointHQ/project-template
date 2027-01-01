# Security policy

## Reporting a suspected vulnerability

Do not open a public issue containing exploit details, access tokens, credentials or private data.

If GitHub private vulnerability reporting is enabled for this repository, use **Security → Report a vulnerability**. Otherwise, contact an authorized project maintainer or MergePoint Administrator through an appropriate private reporting route, without sending secrets or unnecessary personal information. Maintainers should publish a verified security contact before releasing software.

Include a concise description, affected version or commit, safe reproduction details, potential impact, and any relevant redacted evidence. Do not test on systems or data you do not have permission to access.

## Maintainer response

A maintainer should acknowledge the report, assess impact, protect affected users, coordinate remediation and communicate disclosure responsibly. Avoid promises about response times until the project has established them.

## Credential exposure

Revoke and rotate exposed credentials immediately through the issuing service. Removing a secret from the latest commit is not sufficient: coordinate with authorized maintainers before rewriting history. Never post a real secret in an issue, pull request, log or screenshot.

## Release support

Before releasing, maintainers should document supported versions and their security-maintenance policy in this file.
