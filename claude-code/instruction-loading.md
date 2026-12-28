# Instruction file loading: start, compaction, resume, sub-agents

Tested on Claude Code 2.1.330 (2026-12-28) with canary lines in a temp directory, plus the docs at <https://code.claude.com/docs/en/memory> and <https://code.claude.com/docs/en/context-window>.

| Mechanism | Session start | After `/compact` | `--resume` (new process) | Sub-agents |
|---|---|---|---|---|
| `~/.claude/CLAUDE.md`, start-dir and ancestor `CLAUDE.md`, `.claude/rules/*.md` without `paths:` | loaded | re-read from disk | re-read from disk | general-purpose and custom: yes; Explore, Plan, web-fetch: no |
| `--append-system-prompt` | loaded | kept as the startup snapshot | as passed | never |
| SessionStart hook `additionalContext` | if the matcher covers `startup` | summarized away unless the matcher includes `compact` | if the matcher includes `resume` | no |
| SubagentStart hook `additionalContext` | n/a | n/a | n/a | every sub-agent type the matcher covers (capped at 10,000 characters) |

## Findings

- An edit to `CLAUDE.md` inside a running process is not seen until the next compaction: a canary read ALPHA after the edit and BETA after `/compact`.
- `/compact` works headless: `claude -p --resume <id> "/compact"`.
- Docs: "Project-root CLAUDE.md and unscoped rules | Reloaded from disk"; "target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence."
- An `@import` pointing outside the working directory did not load in a headless run.
- Explore and Plan "start without your CLAUDE.md files" (sub-agents docs); a SubagentStart hook is the way to give them rules.

## Not tested

Auto-compaction (docs only), `~/.claude/rules`, lazy loading of subfolder `CLAUDE.md`, `MEMORY.md` reload.
