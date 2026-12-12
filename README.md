[![Skills Over MCP turns a public GitHub repo into an MCP server](.github/skills-over-mcp.png)](https://skillsovermcp.com)

# Agent skills starter repo

Each skill is a Markdown file that teaches your agent one task. [Try these six skills](https://skillsovermcp.com/connect/spencerpauly/skills-repo) in Claude Code, Cursor, Codex, or another MCP client.

## Use your own repo

1. [Create a public repo from this template](https://github.com/spencerpauly/skills-repo/generate).
2. Edit the examples in [`skills/`](skills/) or remove the ones you don’t need.
3. Paste your repo URL into [Skills Over MCP](https://skillsovermcp.com/#connect) and copy the setup instructions for your client.

Your MCP URL stays the same when you push changes. The server caches the skill list for five minutes.

## Examples

| Skill | What it does |
| --- | --- |
| [review-pr](skills/review-pr/SKILL.md) | Reviews a pull request for risks and missing tests. |
| [triage-bug](skills/triage-bug/SKILL.md) | Turns a bug report into a ticket with steps to reproduce it. |
| [write-like-a-human](skills/write-like-a-human/SKILL.md) | Rewrites a draft in your voice. |
| [grill-me](skills/grill-me/SKILL.md) | Questions a plan to uncover assumptions and gaps. |
| [suggesting-skills](skills/suggesting-skills/SKILL.md) | Spots repeated requests you could turn into skills. |
| [ask-database](skills/ask-database/SKILL.md) | Answers questions using a read-only QueryBear connection. |

## Add a skill

Create a file like `skills/release-notes/SKILL.md`. Match the name to the folder and describe when your agent should use it.

```markdown
---
name: release-notes
description: Draft release notes when the user shares a list of merged pull requests.
---

Group changes by feature, fix, or breaking change.
Explain what changed for users and link to each pull request.
```

For longer instructions, link to a supporting file like the [review checklist](skills/review-pr/references/checklist.md).

[Skill format](https://agentskills.io/specification) · [MIT license](LICENSE)
