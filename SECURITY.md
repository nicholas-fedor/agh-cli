# Security Policy

## Supported Versions

Security fixes are released only for the latest version of agh-cli. Before you report an issue, confirm that it still occurs in the [latest release](https://github.com/nicholas-fedor/agh-cli/releases/latest).

| Version        | Supported |
| -------------- | --------- |
| Latest release | Yes       |
| Older releases | No        |

## Scope

This policy covers the agh-cli command-line tool and the `pkg/adguard` Go library. Report a vulnerability in AdGuard Home itself to the AdGuard Home project, as its [security policy](https://github.com/AdguardTeam/AdGuardHome/security/policy) describes.

## Reporting a Vulnerability

Do not report a vulnerability in a public issue, discussion, or pull request.

Report it privately through [GitHub private vulnerability reporting](https://github.com/nicholas-fedor/agh-cli/security/advisories/new). Include the following details:

- The affected version or commit.
- Steps to reproduce the issue, or a proof of concept.
- The impact you observed or expect.

Replace real passwords, tokens, and private endpoints with placeholders before you send the report.

## What to Expect

- You will receive an acknowledgment within 7 days.
- The goal is to release a fix for a confirmed vulnerability within 90 days of the report.
- Progress updates are posted on the private advisory.

## Disclosure

Disclosure is coordinated. After a fixed release is available, the vulnerability is published as a GitHub security advisory that credits the reporter, unless the reporter asks not to be named. Keep the vulnerability private until the advisory is published.
