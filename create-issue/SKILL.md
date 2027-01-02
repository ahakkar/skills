---
name: create-issue
description: Create one issue
argument-hint: "[issue]"
disable-model-invocation: true
allowed-tools: Bash(gh issue list *)
---

- The goal is to draft a new issue to GitHub, using gh commandline tool.
- The only output of the task at hand is potentially a new issue to GitHub.
- Use the pre-existing issue templates below, if there are any, and methods so the contents follow the established issue style.
- Would this issue overlap with an existing issue, is it a duplicate? Check the open issues below before acting, and read the ones that look close.
- When you need to examine the program's docs and code, switch to main branch and pull the latest changes from remote. If the description names a branch, use that instead. If it names an epic, use the remote branch with the epic's number in its name, if there is one (epic #369: `feat/369-calculated-light`, not `feat/1369-other`). If several branches match, ask.
- Suggest the issue contents briefly to user, they must confirm that the suggestion is OK before creating the actual issue to GitHub.
- If the issue belongs to an epic, create it as a GitHub sub-issue of the epic (`gh issue create --parent`).
- What the new issue is initially about, description is provided by user: $ARGUMENTS.

If something is unclear, ask clarifying questions from user before drafting the issue.

## Issue templates

!`git grep --heading "" -- ".github/ISSUE_TEMPLATE*" || echo "None in this folder. If it is not the root of the repository, look there."`

## Open issues

Number and title, the newest 300 at most.

!`gh issue list --limit 300 --json number,title --jq '.[] | "\(.number) \(.title)"' || true`
