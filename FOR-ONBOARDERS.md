# For Onboarders

This kit isn't only for the people learning Claude Code. It's also for the people **onboarding** them.

If you're an operator, consultant, or team lead who wants to get a group of people fluent in Claude Code fast, this kit is your starting point. The PUBLIC repo is the substrate. You add a PRIVATE companion repo with per-learner challenges, and the bridge (stage 04 + stage 08) wires the two together.

This is the productization layer of the kit.

## The pattern

```
PUBLIC (this repo)                       PRIVATE (your companion)
─────────────────────                    ─────────────────────────
claude-onboarding/                       <your-private-repo>/
├── CLAUDE.md (universal)                ├── README.md (private)
├── README.md (universal)                ├── alice.md (per-learner)
├── curriculum/ (11 universal stages)    ├── bob.md
└── .claude/ (skills + hooks)            ├── carol.md
                                         └── ...
```

The public repo is reusable across every engagement you ever run. The private repo gets fresh per client. The bridge between them is `me.json` (created at first-run intake) + stage 04 (gh CLI auth + clone) + stage 08 (Gmail MCP auto-sends you the learner's GitHub username).

## How to onboard a new group

### Step 1: Create the private companion repo

In GitHub, under your account, create a new **private** repo. Name it descriptively. Example patterns:

- `<client-name>-claude-challenges` (e.g., `acme-corp-claude-challenges`)
- `<engagement-name>-onboarding` (e.g., `q3-pilot-onboarding`)

### Step 2: Author per-learner challenge files

One `.md` file per learner, filename = first-name-lowercase (e.g., `alice.md`, `bob.md`, `carol.md`).

Each challenge should be:

- **Concrete.** A buildable artifact, not a strategy doc. Files / scripts / dashboards / HTML / decks.
- **Calibrated.** Drawn from real intake work with that learner. Reference their actual pain points, their actual tools, their actual context. Generic challenges land flat.
- **Threadable.** The challenge has to flow through all 11 stages. It needs git-trackable artifacts (so stage 03/04 land), a skill (stage 05), a hook (stage 06), an MCP touchpoint (stage 07 or 08), a memory file (stage 09), a deployable surface (stage 10), and a research moment (stage 11).
- **Sized for 4-12 hours of work.** Bigger feels overwhelming. Smaller doesn't earn the curriculum.

If you've done intake transcripts with each learner (calls, written interviews, working sessions), draw verbatim from those. The challenge that quotes the learner back to themselves lands hardest.

### Step 3: Send each learner the kit

A simple email or message:

```
Hey <name>,

Want to learn Claude Code? I built a starter kit for you.

1. Install Claude Code: claude.com/code
2. Clone this public repo: github.com/bnnichol-blip/claude-onboarding
3. Open a terminal in it. Run `claude`.
4. Claude will ask you four intake questions. Here's what to answer:
   - Your name: <name>
   - Who sent you: <your name>
   - Their email: <your email>
   - Private companion repo: <your-private-repo-path, e.g., yourgithub/acme-corp-claude-challenges>

That's it. Claude routes from there. 11 stages, 4-8 hours total over however many sessions you want.

When you hit stage 04, message me your GitHub username so I can add you as a collaborator on the private repo.
(Stage 08 will also auto-email me with the username if you'd rather wait.)

Ping me when you're stuck. The kit is designed to push back on weak attempts. That's a feature, not a bug. Walls are normal. Break through them and tell me how it went.
```

### Step 4: Be on standby for stage 04 and stage 08

The two moments your learners need you to be responsive:

- **Stage 04**: they'll send you their GitHub username (either manually or by waiting for the stage 08 auto-email). Add them as a collaborator on the private repo as soon as you see it. Same-day turnaround is ideal.
- **Stage 08**: the auto-email from Claude lands in your inbox with their GitHub username + the private repo URL. Same response: add as collaborator. Reply directly if you want to break some momentum into the conversation.

If you have 10+ learners going through simultaneously, you can batch this. Check your inbox 2-3 times a day for stage 08 emails, add the new usernames in bulk, done.

### Step 5: Be available for walls

The most common walls:

- gh CLI install fails (Windows path issues, Mac Homebrew not installed, Linux package manager weirdness)
- Gmail MCP OAuth doesn't complete (pop-up blockers, wrong Google account selected)
- They want to skip ahead to their challenge before finishing curriculum. DON'T let them. The curriculum is what makes the challenge land.
- They want to fake their way through. Push back. Make them actually do it.

You don't have to be the technical support. Claude handles 80% of walls itself. You're the relationship-level escalation. If Claude is genuinely stuck or the learner is demoralized, your job is to come in, restate the value of pushing through, and get them moving again.

### Step 6: Watch for the finish line

After stage 11, the curriculum routes the learner to their personal challenge file. From there, they're building the real thing. Your role shifts from "onboarder" to "engagement partner." The kit is done. The work begins.

## The case for using this kit at all

If you're onboarding multiple people to Claude Code anyway, this kit:

- Removes the "where do I even start" wall that kills 50%+ of well-intentioned Claude Code adopters before stage 01.
- Standardizes the muscle. Everyone leaves with the same baseline (steering wheel + skills + hooks + git + MCPs + memory + deploy + research).
- Compounds. The MORE engagements you run, the more challenge-file patterns accumulate, the better your future intake work gets.
- Brands the work. Anyone who finishes the curriculum associates Claude Code fluency with whoever onboarded them. That's relationship equity.

## Open-source posture

This kit is MIT-licensed. Fork it, remix it, customize the curriculum for your domain. The only ask: if you build something useful on top of it, ping Ben at [bennichol.com](https://bennichol.com) so he can learn from what you shipped.

If you're using this kit in a paid engagement, please don't strip the credit lines. Brand-build for your own practice on top, but keep the kit's origin visible.

Built by Ben Nichol at [Lefty and Writey LLC](https://leftyandwritey.com).
