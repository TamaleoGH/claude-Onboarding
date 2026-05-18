# Stage 09: Compounding Memory

**Lesson:** Structured memory beats chat history. A `memory/` folder organized by type is how your Claude gets smarter every day instead of forgetting between sessions.

**Time:** ~40 minutes.

**Why this stage exists:** A chat session ends. The context window evaporates. Next session, Claude knows nothing about yesterday unless you tell it.

You already have a partial fix: the `/wrap` skill (stage 05) saves end-of-session notes, and the SessionStart hook (stage 06) surfaces the most recent wrap when you start a new session. That's enough to handle "what was I doing yesterday."

But wraps are CHRONOLOGICAL. They tell you about time. They don't tell you about a person, a project, a recurring concept, a decision you made three months ago. For that, you need STRUCTURED memory. This stage builds it.

This is the deepest stage in the curriculum. It's also the highest-payoff. The pattern you learn here is the spine of how serious Claude Code users compound knowledge across months and years.

---

## The model

Imagine your wraps from the last week. They mention:

- A few people (your engagement partner, a colleague, a client you're working with).
- A couple of projects (the onboarding curriculum itself, whatever your personal challenge will be, a side experiment).
- A few decisions ("I'm going to use Vercel for deploys," "I'll skip the SSH key for now").
- A few recurring concepts ("Chrome MCP works for auth-gated pages, WebFetch doesn't").

If those things live only in dated wrap files, you can't ask Claude "what do I know about Alex?" or "what have I decided about hosting?" without making Claude grep through all your wraps.

The fix: pull recurring entities OUT of wraps and into typed files. One file per person. One per project. One per decision. Claude reads them at session start (via CLAUDE.md @imports or a memory-loading skill).

The convention:

```
memory/
├── people/
│   ├── alex.md
│   └── jamie.md
├── projects/
│   ├── claude-onboarding.md
│   └── side-experiment.md
├── decisions/
│   └── 2026-05-18-vercel-for-deploys.md
└── concepts/
    └── chrome-mcp-vs-webfetch.md
```

Each file has YAML frontmatter at the top so Claude can identify it and search by type:

```yaml
---
type: person
name: Alex Chen
relationship: engagement partner
last_touched: 2026-05-18
---
```

The body is freeform prose. Whatever's useful.

---

## Build it: your first memory file

### Step 1: Pick something to remember

Open your wraps folder. Skim the last few entries. Find ONE recurring entity. It can be:

- **A person** (your engagement partner, a teammate, a friend you've been collaborating with). If you don't have a real candidate yet, write one for yourself (`memory/people/me.md`).
- **A project** (this onboarding curriculum, your personal challenge, anything you're building).
- **A decision** you've made ("I'm using Vercel because X, not Render because Y").
- **A concept** you keep re-deriving ("Chrome MCP vs WebFetch tradeoff").

Pick one. The smaller and more concrete, the better the exercise.

### Step 2: Create the typed folder + file

If you picked a person:

```
mkdir -p memory/people
```

Then create `memory/people/<their-name-lowercase>.md` (e.g., `memory/people/alex.md`).

If you picked a project, swap `people` for `projects`. Same for `decisions` and `concepts`.

### Step 3: Write the file

Open the file. Paste this template (adjust for your type):

```markdown
---
type: person
name: <Their full name>
relationship: <one-line description, e.g., "engagement partner who runs onboarding for me">
last_touched: 2026-05-18
---

## Who they are

<2-4 sentences. Background, role, what they care about.>

## What I know about them

<Bulleted list of facts. Things they've said, things they've built, things you've observed.>

## Open threads with them

<What's currently in motion between you. Conversations not closed. Asks unanswered.>
```

Fill it in with what you actually know. Real content, not placeholder. 5-15 minutes of writing tops.

(Variants for the other types are at the bottom of this file.)

### Step 4: Wire CLAUDE.md to load it

Open the repo's `CLAUDE.md`. Add this block somewhere near the top (after the "Voice + posture" section, before "On every session start"):

```markdown
## Memory imports

@memory/people/<name>.md
```

The `@<path>` syntax tells Claude Code to load that file's contents into context whenever this CLAUDE.md is loaded. From now on, every Claude session in this repo starts with your memory file already loaded.

### Step 5: Restart and verify

Type `/exit`, then `claude`. Ask Claude:

> What do you know about <person's name>?

Claude should answer using the content from your memory file, NOT by re-reading or fabricating. If Claude says "I don't have any information about that person," the @import didn't fire. Check the path in CLAUDE.md is correct and the file exists.

---

## Exit criterion

- `memory/<type>/<name>.md` exists with real content + YAML frontmatter.
- CLAUDE.md `@memory/<type>/<name>.md` imports it.
- You restarted Claude and verified it can answer questions about the entity using the memory file content.

When you've done that, tell Claude **"done with stage 9"** and Claude will log it.

---

## Why this matters

You just shipped the entry-level version of what serious Claude Code users call a **typed-wiki memory**. The pattern compounds in three ways:

1. **Searchable by type.** "Who are all the people in my world?" Glob `memory/people/*.md`. "What decisions have I made about hosting?" Grep `memory/decisions/` for "hosting." Structure makes search work.
2. **Cross-referenceable.** Memory files can reference each other (via `[[wikilink]]` syntax or path links). One file about a person can link to projects they're in. One project file can link to the decisions that shaped it. The graph of relationships emerges from the structure.
3. **Auto-compileable.** Once you have N memory files, you can run a script that auto-generates a "current status" view by reading specific fields across all of them. (Ben's daily Orchestrator dashboard works this way. So does the active-project list in his POSTURE doc.)

This is the same pattern Ben runs in his own day-to-day cross-project memory system. He has 36 people files, 24 project files, 153 decision files, 36 feedback rules, 194 concept nodes. That accretion didn't happen in a day. It started exactly where you started today: with one file.

---

## Variants for other memory types

If you picked a PROJECT:

```markdown
---
type: project
name: <project name>
status: active
last_touched: 2026-05-18
---

## What it is

<2-4 sentences.>

## Current state

<Where things stand right now. What shipped. What's mid-stream. What's blocked.>

## What's next

<First 1-3 actions for next session, sequenced.>
```

If you picked a DECISION:

```markdown
---
type: decision
date: 2026-05-18
topic: <one-line topic>
---

## What I decided

<One sentence.>

## Why

<2-4 sentences. Reasoning, alternatives considered, tradeoffs.>

## What this changes

<Concrete operational implications. What I do differently from here forward.>
```

Append-only rule for decisions: never edit a past decision's body. If you change your mind later, write a NEW dated decision and reference the old one. The old file stays as historical record.

If you picked a CONCEPT:

```markdown
---
type: concept
name: <concept name>
last_touched: 2026-05-18
---

## The rule

<One sentence stating the rule or pattern.>

## Why

<Where this came from. The incident or insight that produced it.>

## How to apply

<Operational guidance. When this fires, what to do.>
```

---

## Optional: go deeper

- Write a SECOND memory file in a different type. Notice how the two files cross-reference. (E.g., your project file mentions your engagement partner. Add a `[[engagement-partner-name]]` link.)
- Convert one of your old wrap files into 2-3 memory files (a person + a project + a decision). Notice what stays in the wrap (the chronological record) vs what graduates to memory (the persistent entity).
- Read the [Obsidian docs](https://help.obsidian.md) for the wikilink syntax. Ben uses Obsidian to navigate his typed-wiki visually as a graph.
- Look at how Ben's setup uses `@imports` AND a compile script that auto-generates index sections. Same pattern, scaled up. The kit you're building IS the seed of the full system.
