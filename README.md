# Skills for AI agents

Skills for [Claude Code](https://code.claude.com/docs/en/skills). An agent starts every session without memory of the last one, so each skill writes down once how a recurring task is done.

| Skill | What it does |
|---|---|
| [`analyze`](analyze/SKILL.md) | Answers one question about a code repository, a scientific paper or a set of documents in a PDF report whose findings cite checkable locations. |
| [`collect-analysis-facts`](collect-analysis-facts/SKILL.md) | Collects facts about a finished agent-assisted analysis into a markdown file. |
| [`create-issue`](create-issue/SKILL.md) | Drafts a GitHub issue, checks for duplicates and creates it once you approve. |
| [`refine-issue`](refine-issue/SKILL.md) | Updates a stale GitHub issue or suggests how to split one that is too big. |
| [`do-issue`](do-issue/SKILL.md) | Implements one GitHub issue on its own branch and opens a pull request. |
| [`store-dev-procedure`](store-dev-procedure/SKILL.md) | Agrees a project's development rules with you and stores them where later sessions load them. |

The skills run only when you type their name, such as `/create-issue`. The issue skills need the [GitHub CLI](https://cli.github.com/) (`gh`), logged in. They load the issue, the issue templates and the open issue titles when they start, so start them from the root of the repository.

## Install

If you have no `~/.claude/skills` folder yet, clone the repo as that folder:

```sh
git clone https://github.com/ahakkar/skills.git ~/.claude/skills
```

If you do, clone it elsewhere and symlink or copy the skills you want:

```sh
git clone https://github.com/ahakkar/skills.git ~/skills
ln -s ~/skills/analyze ~/.claude/skills/analyze
```

Keep the folder name `analyze`: the skill looks for its own files in `~/.claude/skills/analyze/`.

## Example: analyze

Clone a public project, start Claude Code in it and ask a question:

```sh
git clone https://github.com/pallets/click.git
cd click
claude
```

```
/analyze . How well do the tests cover error handling?
```

The agent first proposes a plan and waits for your approval. The result goes in `doc/analysis/<date>-<topic>/` in the analysed project: `REPORT.pdf`, along with the findings, sources and run log behind it. [`analyze/SKILL.md`](analyze/SKILL.md) describes the whole process and the tools it needs.

## License

[MIT](LICENSE)
