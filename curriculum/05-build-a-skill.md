# Stage 05: Build a Skill

**Lesson:** When a prompt works, save it as a skill. Skills are the unit of reuse on a team.

**Time:** ~30 minutes.

**Why this stage exists:** You've already used a skill (stage 02's `/cheat`). Now you build one. The skill you build here is `/wrap`, a session-wrap summarizer that produces a markdown file every time you fire it. You'll use it for the rest of the curriculum, and by stage 09 you'll have a small stack of these notes that you'll fold into Claude's compounding memory.

This stage is doing double duty. You're learning how to author a skill, AND you're seeding the substrate the rest of the curriculum builds on.

---

## What a skill actually is

A skill is a markdown file named `SKILL.md` that lives inside `.claude/skills/<name>/`. The folder name becomes the slash command (`/<name>`). The frontmatter at the top of `SKILL.md` tells Claude how to describe the skill. The body is the prompt itself, exactly as if you typed it yourself, except it triggers via `/<name>`.

Three things make a good skill:

1. **One job.** A skill that does five things is a script. A skill does one thing well, every time, with predictable output.
2. **Idempotent.** Firing the skill twice in a row should be safe. No accidental destruction.
3. **Self-documenting frontmatter.** The `description` field is what Claude uses to decide whether to suggest the skill when you describe a task. Be specific.

---

## Build it: `/wrap`

You're going to write a skill that wraps up your current Claude Code session. It will ask you three short questions, then save the answers as a markdown file in a `wraps/` folder. By the time you're at stage 09, you'll have a stack of these.

### Step 1: Create the skill directory + file

Project-local skills live in their own subdirectory inside `.claude/skills/`, with a file named `SKILL.md` inside. Create both:

```
.claude/skills/wrap/SKILL.md
```

(So: a `wrap/` folder inside `.claude/skills/`, then a `SKILL.md` file inside that folder. The folder name is what becomes the `/wrap` slash command.)

### Step 2: Write the skill

Paste this content into the file:

````markdown
---
name: wrap
description: End-of-session summary. Asks the user three short questions about what they did and what's next, then saves the answers to a markdown file in wraps/. Use at the end of any Claude Code session you want to remember.
---

You are wrapping up the current Claude Code session. Walk the user through three short questions, one at a time. Wait for each answer before asking the next.

1. **"What did you accomplish this session?"** Keep their answer verbatim.
2. **"What's still in progress or blocked?"** Keep their answer verbatim. If they say "nothing," that's fine.
3. **"What's the first thing you'd do next time you sit down?"** Keep their answer verbatim.

After all three answers, save the wrap as a markdown file:

- **Path:** `wraps/<today's-date-YYYY-MM-DD>.md`
- **Create the `wraps/` folder if it doesn't exist.**
- **If a wrap already exists for today, append a `## Session N` heading with the current time and keep the previous content.** Don't overwrite.

The file format:

```
# Session Wrap. <YYYY-MM-DD>

## Accomplished
<answer 1, verbatim>

## In progress
<answer 2, verbatim>

## Next time
<answer 3, verbatim>
```

After the file is written, tell the user the exact path and confirm with one short line: "Wrap saved." Don't pad with commentary.
````

### Step 3: Restart Claude

In the terminal, type `/exit` to leave Claude. Then type `claude` again to restart. Claude reloads the `.claude/` directory and picks up your new skill.

### Step 4: Fire it

Type:

```
/wrap
```

Claude should respond by asking you the first question. Answer all three. Watch the file appear at `wraps/<today's-date>.md`.

If nothing else is on your mind, the first wrap can be small. Try:

- **Accomplished:** "Built my first Claude Code skill, the /wrap skill itself."
- **In progress:** "Curriculum stages 06 through 11."
- **Next time:** "Move to stage 06."

That's a real wrap. Tiny is fine. The point is the muscle.

---

## Exit criterion

- `.claude/skills/wrap/SKILL.md` exists in the repo.
- You restarted Claude and fired `/wrap`.
- A real wrap file lives at `wraps/<today's-date>.md`.

When you've done that, tell Claude **"done with stage 5"** and Claude will log it.

---

## Why this matters

Skills are the unit of reuse for teams. Once you build `/wrap`, you stop re-typing "summarize what I did today" prompts. The skill embeds the question shape, the file format, and the naming convention so every wrap is consistent. Multiply that across `/inbox-triage`, `/draft-reply`, `/competitive-scan`, `/weekly-status`. Every recurring prompt-shape on your team becomes a skill, and the team stops re-typing the work.

The skill you built today is also the seed for stage 09. By the time you reach compounding-memory, you'll have a stack of wrap files. Claude reads them on session start. Your future Claude sessions wake up already knowing what you did yesterday.

---

## Optional: go deeper

- Add a fourth question to `/wrap` (e.g., "any walls you hit?"). Re-fire and watch the new question appear.
- Add a second skill `/standup` that summarizes the last 3 wraps into a one-paragraph standup note. You'll exercise the multi-file read pattern.
- Look at the skill description field on `cheat.md`. Notice how specific it is. That specificity is what makes Claude pick the right skill when you describe a task vaguely.
