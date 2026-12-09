# Security Policy

This is the default policy for mloda-ai repositories that have no
`SECURITY.md` of their own.

## Supported Versions

Security fixes are applied to the default branch of the affected repository
and, where it publishes releases, to the latest release. We do not backport
fixes to older releases. Please upgrade to the latest version before reporting.

| Version        | Supported          |
| -------------- | ------------------ |
| Latest release | :white_check_mark: |
| Default branch | :white_check_mark: |
| Older releases | :x:                |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues,
pull requests, or discussions.** This keeps users protected while a fix is
prepared.

Instead, use one of these private channels:

1. **GitHub Private Vulnerability Reporting** (preferred): open the
   **Security** tab of the affected repository and click
   **Report a vulnerability**. This keeps the report, discussion, and
   coordinated disclosure in one place.
2. **Email**: write to **security@mloda.ai**. Use this if
   the repository's Security tab shows no **Report a vulnerability** button.

Please include as much of the following as you can:

- The affected repository.
- The type of issue (e.g. injection, path traversal, deserialization,
  dependency vulnerability).
- The affected version, module, or file path (and line, if known).
- Step-by-step reproduction or a proof of concept.
- The potential impact and any suggested mitigation.

## What to Expect

We are a small team, so these are goals, not guarantees. We aim to:

- acknowledge your report within 5 business days;
- confirm whether it is a vulnerability, and share our severity assessment
  with you, within 14 days of your report;
- release a fix within 30 days of your report for critical and high severity
  issues, and within 90 days for medium and low ones.

If we miss a goal, we tell you why and when to expect the next step.

## Advisories and CVEs

We handle a confirmed vulnerability in a private
[GitHub Security Advisory](https://docs.github.com/en/code-security/security-advisories)
on the affected repository, where you can follow the fix. We score severity
with CVSS. If a released version is affected, we request a CVE through GitHub
and publish the advisory together with the fixed release, or with the fix on
the default branch if the repository has no releases. We credit you in the
advisory, unless you prefer to remain anonymous.

## Disclosure

We follow coordinated disclosure. Please keep the details private until the
advisory is published, or for at most 90 days after your report, whichever
comes first. If a fix needs longer, we agree on a date with you.

## Safe Harbor

We will not pursue legal action against security research done in good faith
under this policy; we cannot speak for third parties. Good faith means you
test only installations and data that are yours, do not harm other people's
data or systems, and follow the disclosure terms above. If you are unsure whether
something is covered, ask us first at **security@mloda.ai**.

## Scope

In scope:

- The code and content of public mloda-ai repositories that use this policy,
  and the packages released from them.
- Data that this code reads or receives making it run code, read or write
  files, or reach the network beyond what the calling code or the user asked
  for. Feature names, options and plugin configuration are trusted, like the
  code that sets them.
- This code passing data or credentials to somewhere the caller did not send
  them, such as logs or error messages.
- Instructions in our Agent Skills that lead an agent to run code, touch
  files, or send data beyond what the user asked for.
- The release pipeline: GitHub workflows and published artifacts.

Out of scope:

- Code from outside these repositories. Installing a package, plugin or
  Agent Skill trusts it with your process or agent.
- Attacks that require control of your Python environment, your
  configuration, or the code that calls ours.
- Vulnerabilities in dependencies that our use does not expose. Please report
  those upstream; a heads-up to us is still welcome.

Repositories with their own `SECURITY.md`, such as
[mloda](https://github.com/mloda-ai/mloda/security/policy) and
[mloda-registry](https://github.com/mloda-ai/mloda-registry/security/policy),
follow that policy instead.

Thank you for helping keep mloda and its users safe.
