# Stage 05: Build a Skill

**Lesson:** When a prompt works, save it as a skill. Skills are the unit of reuse on a team.

**Time:** ~30 minutes.

**Status:** STUB. Full content drafts in a future session with Ben.

## The short version

You're going to:

1. Find a prompt you've already typed to Claude that worked well (recall from stages 01-04).
2. Save it as a skill in `.claude/skills/<your-skill-name>.md`.
3. Restart Claude.
4. Fire it with `/<your-skill-name>` and watch the same work happen instantly.

A skill file is just a markdown file. The frontmatter at the top tells Claude when this skill fires. The body is the prompt itself.

Example skill files already in the repo:

- `.claude/skills/cheat.md` (the one stage 02 uses)

## Exit criterion

You created a working skill file. You fired it with the slash command. It produced output.

When you've done that, tell Claude **"done with stage 5"** and Claude will log it.

## What's coming in the full version

- Skill frontmatter (`name`, `description`, when Claude auto-invokes vs you typing the slash)
- Skill composition (one skill calling another)
- Skill scope (project-local vs user-global `~/.claude/skills/`)
- When NOT to make a skill (one-off prompts that won't repeat)
