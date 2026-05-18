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

WRAPS_DIR="$(dirname "$(dirname "$(dirname "$(realpath "$0")")")")/wraps"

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
$WrapsDir = Join-Path (Split-Path $PSScriptRoot -Parent | Split-Path -Parent) "wraps"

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

Open `.claude/settings.local.json` (this is your local settings file, gitignored). If it's almost empty, replace its content with this. If it already has a `permissions` block, just add the `hooks` block alongside.

For macOS/Linux/Git-Bash:

```json
{
  "permissions": {
    "allow": [],
    "deny": []
  },
  "hooks": {
    "SessionStart": [
      {
        "command": ".claude/hooks/surface-last-wrap.sh"
      }
    ]
  }
}
```

For Windows (PowerShell variant):

```json
{
  "permissions": {
    "allow": [],
    "deny": []
  },
  "hooks": {
    "SessionStart": [
      {
        "command": "powershell -NoProfile -ExecutionPolicy Bypass -File .claude\\hooks\\surface-last-wrap.ps1"
      }
    ]
  }
}
```

### Step 4: Restart Claude and watch it fire

Type `/exit`. Then `claude`. The hook fires before Claude greets you. You should see your most recent wrap appear in Claude's first response, in the form of "Picking up from last session" plus the file contents.

If you don't see it, the hook isn't firing. Common causes:
- Script not executable (run `chmod +x` again).
- Path mismatch in settings.json (use forward slashes on Mac/Linux, backslashes on Windows).
- Script errors silently. Run it manually first (`./.claude/hooks/surface-last-wrap.sh`) to see if it outputs anything.

---

## Exit criterion

- The hook script exists at `.claude/hooks/surface-last-wrap.sh` (or `.ps1`).
- The script is referenced in `.claude/settings.local.json` under a `SessionStart` block.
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
