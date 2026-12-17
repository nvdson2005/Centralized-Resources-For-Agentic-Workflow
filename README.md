# agentic-workflow

Agent skills for product and engineering workflows.

## Skills

### create-implementation-item

Takes a ticket link from any tracker (Jira, Linear, Monday, Asana, ClickUp, GitHub or GitLab issues, Trello, Notion, Azure Boards) or a rough feature idea. It reads the business context and the code, confirms the intention with you one question at a time, and then drafts:

- a business-level parent item in your tracker (only when there isn't one yet)
- one implementation issue per affected repo, linked to the parent

Nothing is written to the tracker or the code host until you approve a preview. If a tool fails along the way, the skill pauses and tells you how to fix it.

Each project sets its tracker, people, repos, branches and test tools in a small config file. Start from `skills/create-implementation-item/project-config.md` and save the filled copy as `<workspace root>/.claude/create-implementation-item.md`. If it's missing, the skill asks for the values on the first run and offers to save them.

### ticket-orchestrator

Runs several tickets in parallel: one coordinator session talks to you, one worker session per ticket implements in its own worktree. Workers send their questions to the coordinator, which answers from verified sources or asks you. Risky steps (commit, shared deploys, DB writes, PRs) wait for your OK. Works on Orca, plain Claude Code background sessions, or tmux. See `skills/ticket-orchestrator/README.md` for the design and a comparison of the three.

Each project sets worktrees, answer sources and gates in `<workspace root>/.claude/ticket-orchestrator.md`, starting from `skills/ticket-orchestrator/project-config.md`.

### delegate-to-subagents

A short mindset skill. When a request contains clear, independent work, the agent considers handing it to a fresh subagent on an equal or cheaper model to save tokens. It picks the tier, asks you before spawning, and checks the result. See [delegate-to-subagents](skills/delegate-to-subagents/SKILL.md).

## Install

Symlink the skill into your Claude Code skills folder:

```bash
git clone <this repo> ~/Personal/agentic-workflow
mkdir -p ~/.claude/skills
ln -s ~/Personal/agentic-workflow/skills/create-implementation-item ~/.claude/skills/create-implementation-item
```

For one project only, link it into that project's `.claude/skills/` instead. Restart the session, then trigger it with "scope this ticket <url>" or "turn this idea into tickets".

Requirements: `git`. The tracker's MCP server or CLI for reads and writes. `gh` or `glab` for issues. A code index tool is optional.
