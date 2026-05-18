# Stage 11: Targeted Research → Polished Artifact

**Lesson:** Multi-agent research is the boss move. You'll use it in your personal challenge.

**Time:** ~45 minutes.

**Status:** STUB. Full content drafts in a future session with Ben.

## The short version

This is the last stage. After this, you open your personal challenge file (`challenges/<your-name>.md`).

The pattern: spawn N parallel research agents, each owning a specific question. They run in parallel. They report back. A synthesizer agent (or you + Claude) combines the outputs into one polished HTML artifact.

This is the engine behind Jacek's competitor brief, Krishi's Lakers Solver, Amanda's article drafter, Josh's market position deck. Different topics, same pattern.

You're going to:

1. Pick a research topic relevant to your personal challenge (one of: a competitor, a customer, a vertical, a peer-portfolio company).
2. Plan the multi-agent split with Claude: what does each agent research, what does each return.
3. Run the parallel research.
4. Synthesize into one polished HTML report committed to your repo.

## Exit criterion

You ran a multi-agent research pass and shipped one HTML report to your repo. The report is good enough you'd send it to a colleague without embarrassment.

When you've done that, tell Claude **"done with stage 11"** and Claude will log it.

## What's coming next

You're past the first wall. Claude will route you to `challenges/<your-name>.md`. the bespoke piece Ben wrote for you.

Go ship the real thing.

## What's coming in the full version

- The Task tool and how to spawn parallel agents
- Per-agent briefing discipline (each agent gets a tight prompt + verbatim source material + forbidden anti-patterns)
- The "N agents on N independent subquestions" vs "N agents on the SAME question for verification" patterns (different shapes, different use cases)
- HTML report design conventions (header / TL;DR / per-section synthesis / sources / open questions)
- When NOT to use multi-agent (cheap single-pass questions don't earn the orchestration overhead)
