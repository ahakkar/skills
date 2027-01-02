---
name: finish-pr
description: Finish PR
disable-model-invocation: true
---

The PR is reviewed & merged. If a worktree was used, check that the worktree has nothing unmerged, then remove it and its local branch.

GitHub closes the issue of a PR only when the PR is merged to the default branch. If this PR was merged to another branch, such as an epic's branch, check with `gh pr view` that it is merged, then close its issue.
