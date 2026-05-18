# Stage 06: Build a Hook

**Lesson:** Hooks fire on events. They run code automatically when something happens in Claude Code.

**Time:** ~30 minutes.

**Status:** STUB. Full content drafts in a future session with Ben.

## The short version

A skill fires when YOU type a slash command. A hook fires when SOMETHING ELSE happens (you submit a prompt, Claude uses a tool, a session starts, etc.). Hooks are how you automate behavior that should happen every time without you remembering.

You're going to:

1. Look at an example hook in `.claude/hooks/`.
2. Watch it fire (the example does something small + visible. Like injecting today's date into your prompt context).
3. Modify it or write a new one.

## Exit criterion

You wrote or modified one hook. You triggered the event it listens to. You observed the hook output.

When you've done that, tell Claude **"done with stage 6"** and Claude will log it.

## What's coming in the full version

- The hook event taxonomy (SessionStart / UserPromptSubmit / PreToolUse / PostToolUse / Stop)
- Hook configuration in `.claude/settings.json`
- Hooks that block dangerous actions (PreToolUse with exit code 2)
- Hooks that inject context (UserPromptSubmit returning text on stdout)
- The kill-switch principle (always have a way to disable a hook)
