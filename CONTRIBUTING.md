# Contributing

## Branch flow

Use **feature branch → pull request into `develop` → pull request from `develop` into `main`** for all website changes, including documentation and configuration.

1. Start a focused branch from the latest `develop`.
2. Open a PR targeting `develop`. Share the PR in the group and flag overlapping edits before merging.
3. Publish by opening a PR from this repository's `develop` branch into `main`.
4. Use a merge commit for `develop` → `main` so Git retains the shared branch history.

Both shared branches require PRs. Feature branches must not target `main`, and direct pushes to either shared branch are prohibited.

## Urgent changes and synchronization

Flag urgent changes in the group and use the same PR flow. An exceptional fix targeting `main` requires explicit maintainer agreement recorded in the PR and coordination in the group. The source-branch check deliberately rejects such PRs; a maintainer must manage any temporary rule exception and restore enforcement afterward.

Immediately follow an exceptional merge with a `main` → `develop` PR, merged with a merge commit, before continuing normal development. Use the same synchronization PR to recover changes already present only on `main`; do not reset or force-push either shared branch.

## Validation

Run `node --test tests/navigation.test.cjs` and `git diff --check`. For website changes, also check local links, registration destinations, desktop/mobile navigation, keyboard focus, and layout as described in [README.md](README.md).

## Enforcement

The [PR branch flow workflow](.github/workflows/pr-branch-flow.yml) accepts PRs into `main` only from this repository's `develop` branch. PRs into `develop`, including synchronization from `main`, pass the source-branch check.

The workflow alone does not block merging. Maintainers must configure GitHub rules as described in [branch protection setup](docs/branch-protection.md).
