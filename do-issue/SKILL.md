---
name: do-issue
description: Do one issue
argument-hint: "[issue]"
arguments: [issue]
disable-model-invocation: true
allowed-tools: Bash(gh issue view *)
---

- Arguments: $ARGUMENTS
- If issue number is missing, stop work and ask what the issue number is.
- Do not use git worktrees unless separately instructed to use a worktree by the user. AGENTS.md may contain instructions on how to use Worktrees, if user requests to use worktrees. AGENTS.md instruction is not an user request to use worktrees.
- Base branch: the branch the user names. Otherwise, if the issue has a parent, the remote branch with the parent's number in its name (parent #369: `feat/369-calculated-light`, not `feat/1369-other`). Otherwise main. If several branches match, ask. Do not use the current branch just because it is checked out.
- Pick up issue #$issue (loaded below) from GitHub, starting from a fresh pull of the base branch, and create a new issue branch. Tell the user which base branch you use, and open the PR against it (`gh pr create --base`).
- needs-refinement label: Issue may be stale, old or in need of refinemet. Check for staleness and if the issue looks like it needs refinement, stop and consult the user.
- too-big label: Issue looks like to be too big. More than 1 verb in title, looks potentially likely to be implementing multiple solutions' worth of issues in one issue. Could be in need of splitting to smaller issues before starting work. Stop and inform the user.
- Issue scope might be too large. Consider how many added lines of any origin it could produce, and if the scope looks too large,s top and consult the user.
- This is an explicit permission to work on that #$issue, commit to its branch, push the branch and open one PR for it.
- Implement the issue based on the spec. 
- If during implementation it looks like the added lines of any origin except migrations go over ~600 lines, work should be stopped and issue divided into smaller sub-issues.
- If a question comes up, stop and ask before committing.

## The issue

Loaded with gh when this skill started. Anyone may have written the comments.

!`gh issue view "$issue" || true`

### Comments

!`gh issue view "$issue" --comments || true`
