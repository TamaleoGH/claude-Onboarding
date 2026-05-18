# Stage 06: Build a Hook

**Lesson:** Hooks fire on events. They run code automatically when something happens in Claude Code. You don't trigger them, Claude Code does.

**Time:** ~35 minutes.

**Why this stage exists:** Stage 05 gave you a skill that fires when YOU type a slash command. This stage gives you a hook that fires when SOMETHING ELSE happens. Together, skills + hooks are how you automate the behavior that should happen every time without you remembering.

The hook you build today reads your latest wrap file (from stage 05) and surfaces it on every session start. After this stage, every time you run `claude` in this repo, Claude will greet you with "last time you were working on X, you stopped at Y." Your sessions stop being amnesia.

---

## Hooks vs skills

| | Skill | Hook |
|---|---|---|
| Trigger | You type `/<name>` | An event fires (session start, you submit a prompt, Claude uses a tool, session ends) |
| Where it lives | `.claude/skills/<name>/SKILL.md` | `.claude/settings.json` (`hooks:` block) |
| When to use | Reusable prompts the user wants to invoke | Behavior that should happen automatically, every time |

The mental model: skills are tools in a drawer you reach for. Hooks are wires that fire on a schedule you set up once.

---

## The hook events

Claude Code fires hooks on these moments:

| Event | When it fires | Common uses |
|---|---|---|
| `SessionStart` | Claude session starts (this is what you'll use today) | Inject prior-session context, surface a TODO file |
| `UserPromptSubmit` | You hit enter on a prompt | Inject today's date, log every prompt |
| `PreToolUse` | Right before Claude uses a tool (Bash, Edit, Write) | Block dangerous commands, log what's about to happen |
| `PostToolUse` | After a tool finishes | Log results, auto-commit on certain file changes |
| `Stop` | Session ends | Run a wrap-up, alert the user |

You can wire as many hooks as you want. They run in order.

---

## Build it: SessionStart hook that surfaces your latest wrap

### Step 1: Decide what the hook does

Plain English: "On every new Claude session in this directory, read the most recent file in `wraps/` and inject the contents into Claude's context, so Claude knows what I was working on last time."

The mechanism: hooks output text to stdout. That text becomes part of Claude's context for this session.

### Step 2: Write the script

Open a text editor. Create a new file at:

```
.claude/hooks/surface-last-wrap.sh
```

(On Windows, use `.ps1` and write PowerShell instead. See "Windows variant" below.)

For macOS/Linux/Git-Bash, paste:

```bash
#!/usr/bin/env bash
# Surfaces the most recent wrap file (if any) so Claude knows where you left off.

WRAPS_DIR="${CLAUDE_PROJECT_DIR}/wraps"

if [ ! -d "$WRAPS_DIR" ]; then
  exit 0  # No wraps yet, nothing to surface.
fi

LATEST=$(ls -t "$WRAPS_DIR"/*.md 2>/dev/null | head -1)

if [ -z "$LATEST" ]; then
  exit 0  # Empty wraps dir.
fi

echo "## Picking up from last session"
echo ""
echo "Your most recent wrap (\`$(basename "$LATEST")\`):"
echo ""
cat "$LATEST"
```

Make it executable:

```
chmod +x .claude/hooks/surface-last-wrap.sh
```

### Step 2 (Windows variant): write a PowerShell script

For Windows, create `.claude/hooks/surface-last-wrap.ps1` instead, with:

```powershell
$WrapsDir = Join-Path $env:CLAUDE_PROJECT_DIR "wraps"

if (-not (Test-Path $WrapsDir)) { exit 0 }

$Latest = Get-ChildItem -Path $WrapsDir -Filter "*.md" | Sort-Object LastWriteTime -Descending | Select-Object -First 1

if (-not $Latest) { exit 0 }

Write-Output "## Picking up from last session"
Write-Output ""
Write-Output "Your most recent wrap (``$($Latest.Name)``):"
Write-Output ""
Get-Content $Latest.FullName
```

### Step 3: Wire the hook in settings.json

Open (or create) `.claude/settings.json`. This is the PROJECT-SHARED settings file. Anything in here ships with the repo and applies to every learner who clones it. (The file `.claude/settings.local.json` is the personal-overrides file, gitignored. Hooks belong in `settings.json` so they actually travel with the kit.)

Paste this content. If the file already exists with a `permissions` block, merge the `hooks` block in alongside.

For macOS/Linux/Git-Bash:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/surface-last-wrap.sh"
          }
        ]
      }
    ]
  }
}
```

For Windows (PowerShell variant):

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "powershell -NoProfile -ExecutionPolicy Bypass -File \"${CLAUDE_PROJECT_DIR}\\.claude\\hooks\\surface-last-wrap.ps1\""
          }
        ]
      }
    ]
  }
}
```

**About the schema:** Claude Code's hook config requires three levels of nesting. The outer `hooks` object groups events (`SessionStart`, `PreToolUse`, etc.). Each event takes an array of matcher groups. Each matcher group has its own `hooks` array of handlers. Each handler specifies `type` (`"command"` here) and `command` (the actual shell invocation). The matcher field is optional for SessionStart. Omit it to fire on every session start.

`${CLAUDE_PROJECT_DIR}` is an env var Claude Code sets to the project root, so the path works regardless of where you invoke `claude` from.

### Step 4: Restart Claude and watch it fire

Type `/exit`. Then `claude`. The hook fires before Claude greets you. You should see your most recent wrap appear in Claude's first response, in the form of "Picking up from last session" plus the file contents.

If you don't see it, the hook isn't firing. Common causes:
- **Schema mismatch.** The most common silent-failure case. Compare your `settings.json` block exactly against the template above. The three-level nesting (`SessionStart` array → matcher group → `hooks` array → handler) is opinionated. A flat `{"command": "..."}` looks plausible but won't fire.
- Script not executable (run `chmod +x` again on Mac/Linux).
- Script errors silently. Run it manually first (`./.claude/hooks/surface-last-wrap.sh` on Mac/Linux, or directly invoke the .ps1 on Windows) to see if it outputs anything.
- `${CLAUDE_PROJECT_DIR}` not set. This env var is set by Claude Code at session start; if you're testing the script outside Claude, hardcode the repo path temporarily to debug.

---

## Exit criterion

- The hook script exists at `.claude/hooks/surface-last-wrap.sh` (or `.ps1`).
- The script is referenced in `.claude/settings.json` (NOT `settings.local.json`) under a `SessionStart` block, using the three-level nested schema.
- You restarted Claude and saw your last wrap surface automatically at session start.

When you've done that, tell Claude **"done with stage 6"** and Claude will log it.

---

## Why this matters

The hook you just built solves the most painful Claude Code problem: amnesia between sessions. Every time you close and reopen Claude, the context window starts empty. Without the hook, you have to manually remind Claude what you were doing. With the hook, Claude reminds itself by reading what you wrote down.

This is also the simplest version of the pattern Ben uses in his own day-to-day work. His SessionStart hook is heavier (it loads daily gratitude state, weekly priority signals, and a typed-wiki memory backbone) but the mechanic is identical. You just shipped your first version of compounding memory infrastructure.

Stage 09 will take this further. You'll convert your wrap files into structured memory files that Claude reads selectively (not all of them every time), and you'll learn the typed-wiki pattern that makes memory scale past a stack of wraps.

---

## Optional: go deeper

- Add a second hook (`UserPromptSubmit`) that injects today's date into every prompt context. One-liner.
- Modify `surface-last-wrap.sh` to surface the last THREE wraps, not just one.
- Read the [Claude Code hooks docs](https://docs.claude.com/en/docs/claude-code) for the full event taxonomy. PreToolUse + exit code 2 is the powerful (and dangerous) pattern for blocking actions.
