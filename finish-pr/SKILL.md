---
name: finish-pr
description: Finish PR
argument-hint: "[instructions...]"
disable-model-invocation: true
---

The user's own instructions for this run, if any: $ARGUMENTS

The instructions override this skill's defaults where the two conflict.

The PR is reviewed & merged. If a worktree was used, check that the worktree has nothing unmerged, then remove it and its local branch.