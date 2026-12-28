<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/banner-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="./assets/banner-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img alt="Hevlund. The trust layer for AI-written software. The slanted H mark and wordmark above a Launch Score scale from 0 to 100 that ends in a yellow flag." src="./assets/banner-light.svg" width="100%">
</picture>

Hevlund checks applications built with AI coding tools before they reach real users. For each one it writes a Launch Report: a Launch Score from 0 to 100, every finding in full, and a fix prompt per finding to paste into Claude Code, Cursor, Lovable, Bolt, v0, Replit or another AI coding tool.

## Status

Hevlund is in a free open beta. Sign up at [hevlund.com](https://hevlund.com), connect a repository and read your first Launch Report; no payment details are needed. Paid plans start with the launch, and what each one includes is on the [pricing page](https://hevlund.com/pricing).

## How it works

1. **Connect, read-only.** Install the [Hevlund GitHub App](https://github.com/apps/hevlund) on only the repositories you select. It requests read-only access: Contents and Metadata of those repositories and, for sign-in, your email address.
2. **Check against HLRS.** Hevlund runs static analysis against the Hevlund Launch Readiness Standard (HLRS), a versioned standard whose checks reference OWASP and CWE.
3. **Read the Launch Report.** Each finding comes with a fix prompt. Every push triggers a re-scan, and a verification page and badge show the latest result.

## Principles

- **Read-only access.** The GitHub App can read the repositories you select and nothing else. It cannot write to them.
- **Code is not stored.** Source code is read for the scan and never stored.
- **No model training.** Your code is never used to train models, and it is never sent to a language model unless you explicitly opt in.
- **Deterministic scoring.** The same code checked against the same HLRS version gets the same score.
- **Nothing held back.** Every finding is shown in full on every plan.

## Learn more

- [Every check, with what it cannot detect](https://hevlund.com/checks)
- [What an automated code scan cannot find](https://hevlund.com/guides/what-a-code-scan-cannot-find)
- [Is it safe to connect a private repository to a tool?](https://hevlund.com/guides/connect-private-repository-safely)
- [Documentation](https://hevlund.com/docs) and [service status](https://status.hevlund.com)

## Security

To report a vulnerability, email [security@hevlund.com](mailto:security@hevlund.com). Please report privately and give us reasonable time to fix the issue before any public disclosure.

© 2026 Hevlund
