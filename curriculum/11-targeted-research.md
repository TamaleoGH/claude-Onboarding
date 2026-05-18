# Stage 11: Targeted Research → Polished Artifact

**Lesson:** Multi-agent research is the boss move. You'll use it in your personal challenge.

**Time:** ~45 minutes.

**Status:** STUB. Full content drafts in a future session with Ben.

## The short version

This is the last stage. After this, you'll open your personal challenge file if you have one (from your private companion repo, per `me.json.challenge_path`). If you went solo through the kit, this is the finish line itself.

The pattern: spawn N parallel research agents, each owning a specific question. They run in parallel. They report back. A synthesizer agent (or you + Claude) combines the outputs into one polished HTML artifact.

This is the engine behind competitor briefs, market-position decks, vertical-research artifacts, peer-portfolio scans. Different topics, same pattern.

You're going to:

1. Pick a research topic relevant to your personal challenge (one of: a competitor, a customer, a vertical, a peer-portfolio company).
2. Plan the multi-agent split with Claude: what does each agent research, what does each return.
3. Run the parallel research.
4. Synthesize into one polished HTML report committed to your repo.

## Exit criterion

You ran a multi-agent research pass and shipped one HTML report to your repo. The report is good enough you'd send it to a colleague without embarrassment.

When you've done that, tell Claude **"done with stage 11"** and Claude will log it.

## What's coming next

You're past the first wall.

**If you have a private companion repo:** Claude reads `me.json` and routes you to your personal challenge at `<challenge_path>/<challenge_filename>`. Whoever sent you here wrote it for you. Go ship.

**If you went solo:** there's no scripted next step. Pick a real piece of work that has been bugging you and go build it with Claude Code. You now have all the muscle for it.

Either way: the kit's job is done. The real work starts now.

## What's coming in the full version

- The Task tool and how to spawn parallel agents
- Per-agent briefing discipline (each agent gets a tight prompt + verbatim source material + forbidden anti-patterns)
- The "N agents on N independent subquestions" vs "N agents on the SAME question for verification" patterns (different shapes, different use cases)
- HTML report design conventions (header / TL;DR / per-section synthesis / sources / open questions)
- When NOT to use multi-agent (cheap single-pass questions don't earn the orchestration overhead)
