# Release secrets standard

Every CartIQ project releases with the same secret names, so setting up a new project means inheriting the organisation's secrets rather than inventing new ones.

## How each project releases

All release workflows run on a pushed `v*` tag, never on pull requests.

| Repository | Publishes to | How | Secret needed |
|---|---|---|---|
| [cartiq-sdk-python](https://github.com/cartiq-ai/cartiq-sdk-python) | PyPI (`cartiq`) | `pypa/gh-action-pypi-publish` with a trusted publisher on pypi.org (environment `pypi`) | none |
| [cartiq-sdk-ts](https://github.com/cartiq-ai/cartiq-sdk-ts) | npm (`@cartiq/sdk`) | `npm publish --provenance`; the step is skipped while `NPM_TOKEN` is unset | `NPM_TOKEN` until npm trusted publishing is configured |
| [cartiq-cli](https://github.com/cartiq-ai/cartiq-cli), [cartiq-mcp](https://github.com/cartiq-ai/cartiq-mcp) | GitHub Releases (binaries) | `softprops/action-gh-release` with `GITHUB_TOKEN` | none |

## Prefer no secret at all

Where a registry supports **trusted publishing** (OpenID Connect from GitHub Actions), use it instead of a long-lived token. Each package is configured once on the registry's website, and the workflow needs `permissions: id-token: write`.

| Registry | How to publish | Secret needed |
|---|---|---|
| PyPI | `pypa/gh-action-pypi-publish` with a trusted publisher on pypi.org (environment `pypi`) | none |
| npm | `npm publish --provenance` with a trusted publisher on npmjs.com | none (fallback: `NPM_TOKEN`) |
| crates.io | `rust-lang/crates-io-auth-action` with a trusted publisher on crates.io | none (fallback: `CARGO_REGISTRY_TOKEN`) |
| GitHub Container Registry | `docker/login-action` with `GITHUB_TOKEN` and `packages: write` | none |

## Standard secret names

Set these once as **organisation secrets**, available to the public repositories that need them.

| Secret | What it is | Used for |
|---|---|---|
| `NPM_TOKEN` | npm granular access token, publish rights on the `@cartiq` packages only | `npm publish` until trusted publishing is configured |
| `CARGO_REGISTRY_TOKEN` | crates.io API token scoped to `publish-update` for the organisation's crates | `cargo publish`, if a crate is published, until trusted publishing is configured |
| `PACKAGE_REPOS_TOKEN` | Fine-grained personal access token with **Contents: read and write** on package repositories only (for example a Homebrew tap) | Updating package manifests after a release, if one is added |
| `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` | Docker Hub user and access token | Only for projects that also publish to Docker Hub; prefer GHCR |

## Rules

- Never print secrets, and never pass them to steps that run pull-request code.
- Release jobs run only on tags or published releases, never on `pull_request` or `pull_request_target`.
- Give each job the least permissions it needs; set `permissions: {}` or `contents: read` at the top of the workflow and widen per job.
- A failed publish must fail the job. Don't hide it with `|| true` or `|| echo`. (The one exception is the documented skip in cartiq-sdk-ts while `NPM_TOKEN` is unset, which publishes nothing.)
