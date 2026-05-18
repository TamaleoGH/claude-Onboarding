# Stage 09: Compounding Memory

**Lesson:** Structured memory beats chat history. The `memory/` folder is how your Claude gets smarter every day instead of forgetting between sessions.

**Time:** ~40 minutes.

**Status:** STUB. Full content drafts in a future session with Ben. This stage is probably the deepest one in the curriculum.

## The short version

A chat session ends. The context window evaporates. Next session, Claude knows nothing about yesterday unless you tell it.

The fix: write things down. Not in scattered notes. In structured markdown files in a `memory/` folder, organized by type (people, projects, decisions, concepts).

Then `CLAUDE.md` tells Claude to read the right ones at session start. Now your Claude wakes up every morning already remembering what mattered yesterday.

This is the same pattern Ben runs in his own day-to-day cross-project memory system. It's the spine of the whole thing.

You're going to:

1. Create a `memory/` folder in your repo.
2. Write your first memory file (a person, project, or decision. Your pick).
3. Update CLAUDE.md to load that file at session start.
4. Restart Claude and verify it referenced what you wrote.

## Exit criterion

You wrote at least one memory file, wired it into CLAUDE.md load, and verified Claude actually used the content in its next response.

When you've done that, tell Claude **"done with stage 9"** and Claude will log it.

## What's coming in the full version

- The typed-wiki pattern (people / projects / decisions / concepts / feedback / reference)
- Frontmatter discipline (why YAML at the top of every memory file)
- Structural references vs body mentions (only frontmatter + wikilinks count as graph edges)
- Append-only decisions (never edit a past decision, write a new dated one)
- Compile scripts that auto-generate read surfaces from your memory files
- This pattern scales: when one person's notes become the team's notes, the typed-wiki structure is what holds up. Most team info-sharing systems are this pattern at scale.
