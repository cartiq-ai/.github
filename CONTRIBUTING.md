# Contributing to CartIQ open source

Thanks for your interest in contributing. This guide applies to every repository in the `cartiq-ai` organisation that doesn't have its own CONTRIBUTING.md. Where a repository has its own guide, follow that one first.

CartIQ is a grounded market-reasoning API for commerce. The open-source projects around it are:

- **Connect an agent:** [cartiq-mcp](https://github.com/cartiq-ai/cartiq-mcp) (MCP server) and [cartiq-skills](https://github.com/cartiq-ai/cartiq-skills) (Agent Skills and an example agent).
- **Use the API:** [cartiq-cli](https://github.com/cartiq-ai/cartiq-cli), [cartiq-sdk-ts](https://github.com/cartiq-ai/cartiq-sdk-ts), [cartiq-sdk-python](https://github.com/cartiq-ai/cartiq-sdk-python) and [cartiq-ui](https://github.com/cartiq-ai/cartiq-ui) (reference search UI, with a mock mode that needs no key).
- **Commerce data tools:** [cartiq-crawler](https://github.com/cartiq-ai/cartiq-crawler) and [cartiq-citation-tracker](https://github.com/cartiq-ai/cartiq-citation-tracker).

You don't need an API key for most contributions: the SDKs, CLI and UI have tests and mocks that run offline.

## Picking an issue

All open work is on the [CartIQ roadmap board](https://github.com/orgs/cartiq-ai/projects/1). Each item has a Priority (P0 is most urgent) and a Size:

- **S**: under two hours
- **M**: about a day
- **L**: several days

Look for these labels:

- `good first issue`: small, well-defined, good for a first contribution.
- `help wanted`: maintainers would welcome a contribution.
- `agent-ready`: scoped with file pointers and acceptance criteria, so it suits a coding agent (and people who like a clear brief).
- `integration`: connects a project to an agent framework, registry or tool. A good second issue once you know one codebase.

Not sure where to begin? The [organisation page](https://github.com/cartiq-ai) groups open issues into tracks (Rust, SDKs, web and data tools, Agent Skills, curated lists) and suggests a second project that builds on your first.

Issues without `help wanted` usually need a maintainer decision or access to the hosted API or release credentials. You're welcome to comment on them, but please check before starting a PR.

## Claiming an issue

Comment on the issue to say you're working on it, so two people don't do the same work. If you stop, say so in a comment. If a claimed issue has had no activity for two weeks, it's fine to ask whether you can pick it up.

## Reporting a bug or asking for a feature

- **Bugs:** open an issue with steps to reproduce, what you expected, and what happened. For API errors, include the error `code` and the `x-request-id` response header. Never paste your API key.
- **Features:** open an issue first for anything larger than a small fix, so we can agree on the approach before you spend time on it.

## Making a change

1. Fork the repository and create a branch from `main`, named after the issue, for example `fix/42-retry-on-429`.
2. Keep the change focused on one issue. Small PRs get reviewed faster.
3. Run the project's build, test, lint and format commands before you push. Each repository's README or CONTRIBUTING.md lists them, and they match what CI runs.
4. Add or update tests for behaviour you change.
5. Open a pull request that links the issue (`Fixes #42`) and says how you tested it. CI must pass before merge.

Commit messages should say what changed and why, in plain English. If you used a coding agent, that's fine: you're responsible for understanding and standing behind every line in the PR.

## Credit

Every PR gets a review from a maintainer, and contributors are credited in the release notes and on the contributors wall on the [organisation page](https://github.com/cartiq-ai).

Once you have a merged pull request, you can add yourself to [CartIQ talent](https://github.com/cartiq-ai/talent) ([how to join](https://github.com/cartiq-ai/talent/blob/main/JOINING.md)). Your page links your merged pull requests. For more ways to make your work count, read [Standing out as a CartIQ contributor](STANDING-OUT.md).

## Design questions and ideas

If an issue needs a design choice, or you want to propose something new, start a thread in [Discussions](https://github.com/orgs/cartiq-ai/discussions) under **Ideas** before writing a lot of code.

## Questions

Ask in [Discussions](https://github.com/orgs/cartiq-ai/discussions) under **Q&A**. There are no silly questions. For API keys and accounts, see [SUPPORT.md](SUPPORT.md).

## Becoming a member

Contributors with **at least four merged pull requests** are invited to join the organisation's **Contributors** team. (The first three outside members of the team were invited earlier, at the maintainers' discretion; from then on, four merged pull requests is the bar.) Access is per repository: members get triage access on the repositories where they have had pull requests merged, so they can label and close issues, request reviews and help steer pull requests there. When your first pull request is merged in another repository, you are added to that repository too. Membership is a thank-you, not an obligation, and you can leave at any time. Once you accept, you can choose to show your membership publicly on the organisation page.

## Security

Never report a security problem in a public issue, pull request or discussion. Instead, open the affected repository's **Security** tab and choose **Report a vulnerability**, or follow [SECURITY.md](SECURITY.md). Private vulnerability reporting is enabled on every public repository, and only the maintainers can see the report.

If you think an API key has been exposed, rotate it immediately and tell us.

## Code of conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Licence

By contributing, you agree that your contributions are licensed under the licence of the repository you're contributing to (MIT).
