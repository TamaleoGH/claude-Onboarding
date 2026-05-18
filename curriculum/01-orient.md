# Stage 01: Orient

**Lesson:** CLAUDE.md is the steering wheel.

**Time:** ~20 minutes.

**Why this stage exists:** Before you build anything, you need to understand what's actually happening when you typed `claude` in a terminal. The single most important concept in this whole tool is that a file called `CLAUDE.md` shapes everything Claude does. Change that file, change Claude's behavior. Once you grok this, the rest of the curriculum makes sense.

---

## What's actually happening right now

You ran `claude` in this directory. Here's what Claude Code did:

1. Looked for a file called `CLAUDE.md` in this folder (and walked UP the folder tree looking for more).
2. Loaded the contents of every `CLAUDE.md` it found into its context.
3. Treated those instructions as the rules for this session.

That's why Claude is acting like a tutorial guide right now. Because the `CLAUDE.md` in this repo tells it to. If you opened `claude` in a different folder, it would behave differently. If you opened `claude` in a folder with no `CLAUDE.md` at all, it would be the generic Claude Code, with no project context.

**That's the whole game.** `CLAUDE.md` is how you make Claude act the way you want for a specific project. It's literally the steering wheel.

---

## Open the file

Open `CLAUDE.md` (the one in this directory's root). Read the top section. Notice:

- The "Voice + posture" block tells Claude to be direct, no fluff, push you.
- The "On every session start" block is the routing logic that just fired on you.
- The "When they get stuck" block is what Claude does when you stall.

This is the file shaping every word Claude has said to you so far.

---

## Try it: change Claude's behavior in 60 seconds

Here's the exit criterion. You're going to edit CLAUDE.md, restart Claude, and watch its behavior change.

1. Open `CLAUDE.md` in any text editor (VS Code, nano, vim, Notepad. Doesn't matter).
2. Find the "Voice + posture" section near the top.
3. Add a new bullet to the bottom of that list: `- End every response with the word "Aboveboard."`
4. Save the file.
5. In the terminal, type `/exit` to leave Claude.
6. Type `claude` again to restart.
7. Ask Claude anything. "what's stage 01 about?" works.
8. Notice the response ends with **Aboveboard.**

Congrats. You just steered Claude.

**Now undo it:** open `CLAUDE.md` again, delete the "Aboveboard" line, save. Restart Claude. The behavior is back to default.

---

## Why this matters

Every project you ever build with Claude Code lives or dies by its `CLAUDE.md`. A good one is short, specific, and tells Claude exactly what context to load and how to behave. A bad one is bloated, vague, or missing. And Claude defaults to generic-assistant mode that wastes your tokens and your time.

The next stages teach you the other moves (skills, hooks, MCPs, git, deploy). But all of them ultimately flow back through `CLAUDE.md`. the file that decides what Claude even cares about for this project.

---

## Exit criterion

You edited `CLAUDE.md`, restarted Claude, observed the behavior change, and undid the edit.

When you've done that, tell Claude **"done with stage 1"** and Claude will log it in `me.json` and route you to stage 02.

---

## Optional: go deeper

Not required, but if you're curious:

- Look at the official Anthropic best-practices CLAUDE.md template: https://docs.claude.com/en/docs/claude-code (search "CLAUDE.md").
- Notice the `CLAUDE.md` in this repo is *not* short. It's a heavy tutorial-guide file because it has a specific job. Most project `CLAUDE.md` files are 30-100 lines.
- Open `CLAUDE.md` in any other repo on your machine (if you have one). See how different it is from this one.
