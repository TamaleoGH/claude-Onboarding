# Stage 11: Targeted Research

**Lesson:** Multi-agent research is the boss move. Spawn N parallel agents on N independent questions, synthesize the outputs into one polished artifact.

**Time:** ~45-60 minutes.

**Why this stage exists:** This is the last stage. By the time you finish it, you'll have used every Claude Code primitive (skills, hooks, MCPs, memory, deploy) in service of producing one real research artifact.

The pattern you learn here is what separates "Claude is helpful" from "Claude is the engine behind serious analytical work." Competitive briefs, market-position decks, due-diligence one-pagers, vertical research, peer-portfolio scans. All the same shape underneath: N agents on N questions, synthesizer combines the outputs, polished deliverable ships.

---

## The pattern

Don't ask one agent five questions. Spawn five agents on one question each.

Why this matters:

- **Parallel execution.** Five agents running at once finish in roughly the time of one. Throughput multiplies.
- **Independent context.** Each agent gets a tight brief, their own context window, no cross-contamination. The output is sharper because each agent stays focused.
- **Verifiable.** When two agents on the same question agree, your confidence is higher. When they disagree, you know there's something to dig into.
- **Composable.** The synthesizer (you + Claude, or a dedicated agent) takes structured outputs and assembles them. The assembly is fast because each input is already focused.

You'll use this in three flavors:

| Pattern | Use when |
|---|---|
| **N agents on N independent questions** | Breadth scans, source aggregation, "tell me about these 5 things." |
| **2 agents on the SAME question** | Verification. They must agree on key facts before you trust the output. |
| **N agents per direction, 1 substrate** | Design exploration, voice variants, mockup comparison. |

This stage builds the first flavor (N agents on N questions). The other two are variants of the same shape.

---

## Build it: a real research artifact

### Step 1: Pick a real topic

The topic must be:
- **Real.** Something you actually want to know about, not a toy example.
- **Decomposable.** It splits cleanly into 3-5 sub-questions, each answerable independently.
- **Bounded.** You'd expect ~1-2 paragraphs of synthesis per sub-question, not a thesis.

Candidates from real-world Claude Code workflows:
- **A competitor scan.** Pick 3-5 companies in your competitive space. Each agent profiles one (positioning / customers / pricing / recent news).
- **A peer-portfolio scan.** If you work at a VC-backed company, pick 3-5 peer portfolio companies your investor mentions. Same fields each.
- **A target prospect scan.** If you're in sales, pick 3-5 prospect companies. Each agent finds the right buyer + tech stack + recent signals.
- **A market-trend scan.** Pick a vertical you're entering. Agents map the dynamics, key players, recent moves.
- **A learning-path scan.** Pick 3-5 books/courses/papers on something you want to learn. Each agent summarizes one + ranks usefulness for your goal.

If you can't pick one, default to a competitor scan in your industry. Easiest to brief, always useful.

### Step 2: Brief each agent tightly

Open your Claude session. Tell Claude:

> I want to run a multi-agent research pass on <topic>. I'm going to ship the synthesis as a polished HTML page that lives next to my graduation page from stage 10.
>
> Help me write a tight briefing template that each sub-agent will receive. Each agent gets the same template, but their assigned subject (one of the N items) plus the specific fields I want them to find.

Co-design the brief with Claude. A good per-agent brief is:

```
You are researching <SUBJECT>. Your job is to fill in these fields and only these fields:

- Headline positioning (1 sentence)
- 3 most-important facts about them (bulleted)
- Most recent significant news (1-3 sentences, with date)
- One quotable line from their official materials
- One non-obvious observation you'd flag for me

Source rules: cite every fact with a URL. If you can't find a fact, write "unverified" rather than guessing.
Format rules: return your output as markdown, no preamble, no signoff.
Time budget: ~5-10 minutes per agent.
```

Tight is better than open-ended. The agents are not journalists, they are field-fillers.

### Step 3: Spawn the agents in parallel

Tell Claude:

> Spawn N sub-agents in parallel using the Agent tool. Each gets the briefing template I wrote. Each is assigned one of these subjects: <list>. Have them write their outputs to `research/<subject-slug>.md`. Report back to me when all N are done.

Claude uses the Agent tool to spawn them concurrently. They run in parallel. Each writes its output file. The output paths come back in Claude's report.

If any agent comes back with "unverified" or weak findings, that's signal. It usually means the subject is harder to research than you thought, OR the brief was too tight to find what's actually out there.

### Step 4: Synthesize into one polished HTML artifact

With all N markdown files in `research/`, tell Claude:

> Read all files in `research/`. Synthesize them into one polished HTML page at `<topic-slug>.html`. Structure:
>
> - Page title + your name + today's date
> - 1-paragraph TL;DR across all subjects
> - One section per subject (use their headline as the section title), with the fields rendered as readable prose, not raw bullets
> - One "Open questions" section at the end, surfacing anything that came back unverified or surprising
> - Source links at the end
>
> Style: match the graduation page from stage 10. Same font, same vibe. Clean, readable, would not look out of place on LinkedIn.

Claude reads, synthesizes, writes the HTML. Open it locally in a browser. Read it as if you're seeing it for the first time. If it's not good enough that you'd send it to a colleague without embarrassment, iterate.

### Step 5: Ship it via the stage-10 pipeline

```
git add research/ <topic-slug>.html
git commit -m "Multi-agent research artifact: <topic>"
git push
```

Vercel rebuilds. Your new artifact is live at `<your-vercel-url>/<topic-slug>.html`.

---

## Exit criterion

- A real topic, decomposed into 3-5 subjects.
- N sub-agents ran in parallel, each producing a markdown file in `research/`.
- One polished HTML synthesis exists at `<topic-slug>.html`.
- The HTML is committed, pushed, deployed via Vercel.
- The deployed URL returns the artifact (curl check returns 200).
- You would not be embarrassed to send the URL to a colleague.

When you've done that, tell Claude **"done with stage 11"** and Claude will log it.

---

## What's coming next

You're past the first wall.

**If you have a private companion repo** (per `me.json.private_repo_url`): Claude reads `me.json` and routes you to your personal challenge at `<challenge_path>/<challenge_filename>`. Whoever sent you here wrote it for you. Go ship.

**If you went solo:** there's no scripted next step. Pick a real piece of work that has been bugging you and go build it with Claude Code. You now have all the muscle for it.

Either way: the kit's job is done. The real work starts now.

---

## Why this matters

Multi-agent research is the highest-payoff pattern in Claude Code. Most "I need to research X" tasks are decomposable into N parallel reads + a synthesis pass. Once you've felt the pattern work, you'll reach for it constantly:

- Weekly competitive monitoring (re-run the same scan, diff against last week).
- Pre-meeting prep (research 3 attendees in parallel, synthesize a one-page brief).
- Vendor evaluation (4 vendors, 6 fields each, comparison table).
- Inbound prospect triage (researcher agents profile every new lead, sales reps see only the curated output).

The pattern scales. The same shape works for 5 subjects or 50. The synthesis pass gets a little more involved at higher N, but the parallel-spawn-and-write-files mechanic is identical.

---

## Watch-outs

- **Don't over-brief.** Tight is good. Specifying every word the agent should write is anti-pattern. Trust them to fill the fields, then refine the brief if outputs are inconsistent.
- **Don't under-verify.** If an agent says "X is the #1 vendor in the space" with no source, that claim doesn't go in your synthesis. Quote with sources, or omit.
- **Watch token cost.** N parallel agents each consume context. Five agents reading the web for 10 minutes each costs real tokens. If you're on free-tier API limits, batch over time rather than running all at once.
- **The synthesis is YOUR voice.** The agents wrote in their own voice. The synthesis pass has to flatten everything into one consistent voice and POV. That's your edit pass, not theirs.

---

## Optional: go deeper

- Build a `/research <topic>` skill that wraps the whole flow: decompose, spawn, synthesize, render HTML. Future runs become one command.
- Add a Stop hook that fires the curl-200 check on every deploy from a `research/` push.
- Look at the [parallel-research-output-files](https://github.com/bnnichol-blip/claude-onboarding) pattern in Ben's banked concepts. The N-agents-writing-files shape is the canonical version of what you just did.
- Re-run the same research monthly. The diff between runs becomes its own artifact: "what changed in this space since last month."
