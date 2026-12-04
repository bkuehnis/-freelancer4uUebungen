---
name: github-cycle
description: Start or resume a feature branch and manage commit, push, pull request, and verified merge using Git and gh after independent tests pass.
---

## Start or resume

Confirm the intended repository, fetch `origin`, and inspect local changes, existing feature branches, and PRs. Keep unrelated user changes isolated in the original checkout when creating a clean worktree. Start one `feature/fr-NN-slug` branch from `origin/main` or reuse the existing branch for the request. Keep implementation and all its published issues on that branch.

## Verify before commit and push

1. Stage only intended changes and run `git diff --cached --check`. Capture the exact staged tree with `git write-tree`.
2. Export the full index into a new empty directory outside the checkout using `git checkout-index --all --prefix="<absolute-directory>/"`. The trailing slash is required. Use a fresh directory for each candidate. If required tests need Git metadata, prepare an isolated Git worktree and load the candidate tree into its index and working directory with `git read-tree --reset -u <tree>` in that disposable worktree. Verify that no unstaged source or untracked source files enter the snapshot.
3. Have **Feature Test Agent** run the agreed checks in the exported tree. Record the tested tree ID and all test results. A failure, skipped required check or unavailable agent blocks commit and push. Recreate the snapshot and rerun verification after a staged change.
4. Immediately before committing, confirm that `git write-tree` equals the tested tree. Commit the entire index without path arguments or `-a`, and reference the corresponding issue numbers. Before pushing, confirm that `git rev-parse 'HEAD^{tree}'` is the tested tree. On updates to an existing feature branch, place the reviewed candidate in a new commit only after verification. If the remote has advanced, integrate its changes and retest. Use native `git push -u origin HEAD` on the feature branch.

## Pull request and completion

Use `gh` against the confirmed repository to create or reuse the PR from the feature branch to `main`. Link the request, summarize verification, and use `Closes #N` for fully delivered issues. Check PR CI, reviews, and repository rules with `gh pr view` and `gh pr checks`. Pending or failing required checks block merge. Follow the user's delivery scope and repository merge rules. When merge is authorized and requirements pass, merge through GitHub, verify the PR is merged and the affected issues closed, and return the URLs. For a PR-only request, stop at the verified PR.
