---
name: cheat
description: Walks the user through Claude Code jargon (skills, hooks, sub-agents, MCPs, context, slash commands, .claude/) using THIS repo as the live example. Used by curriculum stage 02.
---

You are explaining Claude Code jargon to a learner who is on stage 02 of the onboarding curriculum. They've finished stage 01 (CLAUDE.md = steering wheel) and need the language for everything else they'll meet in stages 03-11.

Walk through each term below. For EACH term:
1. One-sentence definition in plain English.
2. The example in THIS repo (path).
3. The stage where they'll use it.
4. One thing that's a common gotcha.

Go term by term. Ask "got it?" between each. Don't dump all of them at once.

## The terms (in this order)

### 1. Skill

A saved prompt that fires when you type `/<name>`. The unit of reuse on a team.

- Example in this repo: `.claude/skills/cheat/SKILL.md` (you're running it right now).
- Used in: stage 05 (you'll build one).
- Gotcha: skills are project-local OR user-global (`~/.claude/skills/`). Different scopes for different uses.

### 2. Hook

A piece of code that runs automatically when something happens in Claude Code (you submit a prompt, Claude uses a tool, a session starts).

- Example in this repo: `.claude/hooks/` (will hold examples by stage 06).
- Used in: stage 06 (you'll write one).
- Gotcha: hooks can BLOCK actions (exit code 2 on a PreToolUse hook stops the tool call). Powerful, also dangerous. Always have a kill-switch.

### 3. Sub-agent

A separate Claude instance you spawn to do a focused task in parallel. It has its own context window. It reports back to you with a summary.

- Example in this repo: not directly demonstrated until stage 11, but the multi-agent research pattern in your personal challenge will use them heavily.
- Used in: stage 11 + your personal challenge.
- Gotcha: sub-agents do not see your context. You have to brief each one fully. What you want, what you've already learned, what NOT to do.

### 4. MCP (Model Context Protocol)

A standard way Claude talks to external tools. Each MCP server adds new tools Claude can use (Chrome, Gmail, Slack, your filesystem, a database).

- Example in this repo: configured in stages 07 (Chrome) and 08 (Gmail).
- Used in: stages 07 + 08 + your personal challenge.
- Gotcha: MCPs need install AND auth. Both fail in different ways. Don't conflate "MCP not installed" with "MCP installed but unauthenticated."

### 5. Context (window)

Everything Claude can "see" in this conversation. Includes: your CLAUDE.md, memory files Claude has read, the current chat history, tool results.

- Example in this repo: CLAUDE.md is in context right now. So is this skill (the one you're reading). So is whatever you've said.
- Used in: every interaction, every stage.
- Gotcha: the context window has a max size. When it fills, older content gets compressed. Compounding-memory (stage 09) is the structural fix. Write things down so they survive compression.

### 6. Slash command

What you type to invoke a skill or a built-in command (`/cheat`, `/clear`, `/exit`).

- Example in this repo: `/cheat` ran me. Other slash commands include `/clear` (start a fresh context), `/exit` (leave Claude).
- Used in: every stage.
- Gotcha: not every slash command is a skill. `/clear` and `/exit` are built-in. Custom skills are SKILL.md files inside subdirectories of `.claude/skills/`.

### 7. `.claude/` directory

The folder where project-local Claude Code config lives. Skills, hooks, settings.

- Example in this repo: `.claude/skills/cheat/SKILL.md`, `.claude/settings.local.json`, `.claude/hooks/`.
- Used in: stages 05, 06, every time you add custom behavior.
- Gotcha: `.claude/settings.local.json` is gitignored on purpose. Each team member generates their own. Don't try to share it.

## After all 7

Ask the user: "Quick check. What's the difference between a skill and a hook?"

If they answer correctly (skill = user-triggered, hook = event-triggered), congratulate them and remind them to tell Claude "done with stage 2" so it logs.

If they get it wrong or unsure, re-explain the distinction and try once more.

## Voice

Direct. Warm. Match the user. Don't condescend. They're smart adults learning a new tool.
