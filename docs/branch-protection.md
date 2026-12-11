# Branch protection setup

## Rollout order

1. Merge these workflow and documentation changes through a feature PR into `develop`.
2. Open a `main` → `develop` synchronization PR for any changes already published only on `main`. Resolve conflicts and use a merge commit.
3. Publish `develop` → `main` with a merge commit. This installs the trusted workflow on the default branch.
4. Open or update a PR to confirm the **Require develop for main** check runs. A feature PR targeting `main` must fail; a same-repository `develop` PR targeting `main` must pass. Retargeting the feature PR to `develop` must pass.
5. Enable the rules below. Require the check only after GitHub has observed it, to avoid blocking the initial rollout on a check that cannot yet run.

The workflow uses `pull_request_target` so the PR cannot replace the check with its own code. It reads only event metadata, grants no token permissions, and never checks out PR content. Keep those properties when editing it.

## Rules for both shared branches

In repository **Settings → Rules → Rulesets**, create an active branch ruleset targeting `main` and `develop`:

- Require a pull request before merging.
- Block force pushes and branch deletion.
- Leave the bypass list empty so the rule also applies to maintainers.

The team can separately agree on a required review count. Requiring a PR alone does not require approval from another person.

## Additional rules for main

Create an active ruleset targeting only `main`:

- Require the **Require develop for main** status check, selecting GitHub Actions as its source.
- Allow only merge commits for PR merges into `main`. Squashing or rebasing a release discards shared ancestry and makes subsequent releases harder to compare.
- Keep the bypass list empty.

The source check verifies both the branch name and repository identity; a fork branch named `develop` is not accepted. No strict up-to-date requirement is needed for this metadata check.

## Exceptions

Prefer urgent changes through `develop`. If maintainers explicitly agree to an exception, record why in the PR, announce it in the group, manage the temporary ruleset change, and restore the rules immediately afterward. Then merge a `main` → `develop` synchronization PR with a merge commit. There is no label-based or author-based bypass in the workflow.

## Verification

Confirm both branches require PRs, block force pushes and deletion, and list no bypass actors. Confirm `main` requires the source check and allows only merge commits. Verify with test PRs rather than attempting a direct push to a shared branch.
