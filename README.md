# yuantao313/actions

Reusable AtomGit and general CI stages. This repository contains shared
building blocks, not a project-specific workflow suite.

This is a new-repository organization and review pass. Existing workflows in
`ascend-catlass/actions` are retained and have not been redirected here. Consumer
migration requires the owner's confirmation.

## Catalog

| Area | Stages |
| --- | --- |
| AtomGit | `atomgit-api`, `atomgit-pr-metadata`, `atomgit-checkout-pr`, `atomgit-pr-status`, `atomgit-issue-context`, `atomgit-issue-comment`, `atomgit-release` |
| General CI | `install-python-requirements`, `trust-checkout` |

The [catalog](docs/CATALOG.md) describes boundaries, prerequisites and outputs.
The [review and migration plan](docs/MIGRATION.md) lists the components deliberately
left in the original project and the decisions still awaiting confirmation.

All runtime platform names, environment variables and routes use **AtomGit**,
`ATOMGIT_TOKEN`, `https://atomgit.com`, and `https://api.atomgit.com/api/v5`.
The API root is supported by [AtomGit's official OpenAPI documentation](https://docs.atomgit.com/docs/apis/).
A read-only check against the new API domain succeeded during preparation.

## Composing Issue stages

Compose context and publication as separate steps. The context
stage is repository-independent and records an exact source SHA. The publication
stage checks that the Issue and discussion did not change, only updates its own
marker-bearing comment, and verifies the final body by GET. A caller must serialize
runs for each Issue to prevent concurrent first-time comments.

Model attribution is optional. When supplied, the raw id is appended exactly as
`<sub>By model-id</sub>`. There is no fixed provider/model restriction. The shipped
prompt follows the author's language and uses polite, natural prose without generic
baseline disclaimers. Callers can provide their own trusted prompt file.

There is no live Issue-reply workflow in this repository. Examples belong to the
caller, which supplies its events, permissions, secrets, concurrency and review policy.

## Validation

The new repository CI runs transport and business-operation tests with fake service
responses, a fake CLI executing the actual inline Bash, and isolated checkout tests.
It does not use enterprise credentials, publish comments or upload releases.
Consumer rollout remains subject to owner confirmation.

This public repository contains 9 general stages. Hardware and vendor-specific
components remain in internal staging and the original repository.
