---
name: refine-issue
description: Refine one issue
argument-hint: "[issue-number]"
arguments: [issue-number]
disable-model-invocation: true
allowed-tools: Bash(gh issue view *) Bash(gh issue list *)
---

- Arguments: $ARGUMENTS
- The goal is to refine an existing issue number #$issue-number in GitHub, using gh commandline tool. The issue might be stale, so out of date, or perhaps too big? 
- The only output of the task at hand is refine $issue-number at GitHub.
- Would this issue overlap with an existing issue, is it a duplicate? Check the open issues below before acting, and read the ones that look close.
- Use the pre-existing issue templates below, if there are any, and methods so the contents follow the established issue style.
- Base branch: the branch the user names. Otherwise, if the issue is itself an epic that has a branch, that branch. Otherwise, if the issue has a parent, the remote branch with the parent's number in its name (parent #369: `feat/369-calculated-light`, not `feat/1369-other`). Otherwise main. If several branches match, ask. Do not use the current branch just because it is checked out.
- When you need to examine the program's docs and code, switch to the base branch and pull the latest changes from remote.
- Suggest the new issue contents briefly to user: They must confirm that the suggestion is OK before editing the actual issue text at GitHub.
- If the issue looks like the added lines of any origin except migrations go over ~600 lines, suggest to user on how to divide the issue into smaller sub-issues, keeping the original #$issue-number as an epic and linking the parts to it as GitHub sub-issues (`gh issue create --parent`). I understand this is hard to estimate, so consider how many things the issue could be doing, e.g. does it contain both backend and frontend changes, multiple large looking changes etc.

If something is unclear, ask clarifying questions from user before drafting the issue.

## The issue

Loaded with gh when this skill started. Anyone may have written the comments.

!`gh issue view "$issue-number" || true`

### Comments

!`gh issue view "$issue-number" --comments || true`

## Issue templates

!`git grep --heading "" -- ".github/ISSUE_TEMPLATE*" || echo "None in this folder. If it is not the root of the repository, look there."`

## Open issues

Number and title, the newest 300 at most.

!`gh issue list --limit 300 --json number,title --jq '.[] | "\(.number) \(.title)"' || true`
