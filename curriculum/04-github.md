# Stage 04: GitHub

**Lesson:** GitHub is git's social layer. The developer's frontdoor. Authentication, private repos, the gh CLI.

**Time:** ~30-60 minutes (longer if you don't have a GitHub account yet and have to wait for Ben to send the collaborator invite).

**Why this stage exists:** Stage 03 was local-only git. This stage adds the network. You'll learn how developers actually move code between machines, prove who they are to a remote server, and access private resources. The concrete deliverable: your personal challenge for this curriculum is sitting in a private repo Ben created for you. By the end of this stage, you'll have it cloned to your machine.

**Heads-up: this stage has a synchronous wait built in.** If you don't have a GitHub account, you'll create one, then send your username to Ben so he can invite you to the private repo. That invite arrives via email, usually within minutes if Ben is at his desk. While you wait, keep going with the gh CLI install + auth so you're ready to clone the moment the invite lands.

---

## What you're about to do

The 8 personal challenges Ben wrote for you and your teammates are in a separate **private** repo: `trueloyal-claude-challenges`. You'll learn to:

1. Create a GitHub account if you don't have one.
2. Accept Ben's invitation to be a collaborator on the private repo.
3. Install + authenticate the `gh` CLI (GitHub's command-line tool).
4. Clone the private repo to your machine.
5. Tell Claude where you cloned it (Claude updates `me.json`).

This is the workflow real developers use every day. It's also one of the highest-friction first-time experiences in software. Walk through it once with Claude as your guide, and the wall is gone forever.

---

## Step 1: GitHub account

Most of you don't have a GitHub account yet. That's normal. Engineers live there. The rest of us are about to learn why.

**If you already have a GitHub account:** sign in at [github.com](https://github.com). Note your username. Skip to step 2.

**If you don't:** open [github.com](https://github.com) and click Sign Up. The flow:

1. Enter an email address (your TrueLoyal email is fine, or personal).
2. Create a password.
3. Pick a username. Use real-name-ish or something memorable. This will be public-ish. You can change it later if you hate it.
4. Verify your email (check inbox, click the link).
5. **Skip everything else they try to upsell you on.** No Copilot subscription. No team setup. No SSH keys. No 2FA right now. Get into the dashboard and stop there. You can come back to harden the account later.

That's the account. 90-120 seconds of work.

---

## Step 2: Send Ben your GitHub username so he can invite you

Before you can access the private repo with your personal challenge, Ben needs to add you as a collaborator. He doesn't know your username until you tell him.

**Tell Claude:** "My GitHub username is `<your-username>`."

Claude will message Ben (or queue a message for him) to send you a collaborator invite to `bnnichol-blip/trueloyal-claude-challenges`. If Ben is at his desk, expect the invite in your email within minutes. If it's evenings or weekends, might be hours.

**While you wait:** keep going with step 3. You can install + auth the gh CLI without the invite. The invite just gates the clone step (step 5).

---

## Step 3: Accept Ben's collaborator invite (when the email arrives)

When the GitHub invite email lands, click the link in it. It opens GitHub and shows an "Accept" button. Click. You now have read access to a private GitHub repo.

**If the email lands in spam:** check there first. GitHub invitation emails come from `noreply@github.com`. Mark them as not-spam so future ones land in inbox.

**If 30+ minutes pass and no email:** tell Claude. Claude will follow up with Ben to verify the invite was sent to the right username.

---

## Step 4: Install gh CLI

The `gh` command is GitHub's official command-line tool. It handles auth, repo cloning, PRs, all of it. Install instructions:

- **macOS:** `brew install gh`
- **Windows:** `winget install --id GitHub.cli` (or download from [cli.github.com](https://cli.github.com))
- **Linux:** see [cli.github.com](https://cli.github.com)

After install, run `gh --version` to confirm it's there.

---

## Step 5: Authenticate gh CLI

Run:

```
gh auth login
```

Follow the prompts:

- "What account do you want to log into?" → GitHub.com
- "What is your preferred protocol?" → HTTPS (easier than SSH for now)
- "Authenticate Git with your GitHub credentials?" → Yes
- "How would you like to authenticate?" → Login with a web browser

A code shows up. Press Enter. Your browser opens. Paste the code. Approve. Done.

Run `gh auth status` to confirm you're logged in.

---

## Step 6: Clone the private challenges repo

Decide where on your machine you want it. Anywhere is fine. A common choice is your `Desktop/` folder.

```
cd ~/Desktop
gh repo clone bnnichol-blip/trueloyal-claude-challenges
```

(On Windows, swap `~/Desktop` for `C:\Users\<your-name>\Desktop` or just `Desktop` if you're already in your home directory.)

After it finishes, a new folder `trueloyal-claude-challenges/` exists with 8 markdown files inside. Don't open them yet. House rules: no peeking.

Get the **absolute path** of that folder. On macOS/Linux: `cd trueloyal-claude-challenges && pwd`. On Windows PowerShell: `cd trueloyal-claude-challenges; (Get-Location).Path`. Copy the result.

---

## Step 7: Tell Claude where you cloned it

Switch back to the terminal where Claude is running. Tell it:

> I cloned the challenges repo to `<paste-absolute-path>`.

Claude updates `me.json` with that path. From stage 11 forward, when you ask Claude to open your challenge, it knows where to find it.

---

## Exit criterion

- You have a GitHub account.
- You accepted the collaborator invite to `bnnichol-blip/trueloyal-claude-challenges`.
- `gh auth status` shows you're logged in.
- The repo is cloned somewhere on your machine.
- Claude has updated `me.json` with the `challenge_path`.

When you've done all of that, tell Claude **"done with stage 4"** and Claude will log it.

---

## What if you hit a wall?

Some of these steps are surprisingly fiddly the first time. Don't push through alone. Ask Claude. Specifically:

- **"`gh` command not found after install."** Path issue. Tell Claude your OS and Claude will help fix it.
- **"Auth browser flow timed out."** Common. Run `gh auth login` again.
- **"Permission denied when I clone."** Either the invite hasn't been accepted yet (check email), or your local gh is logged in as a different GitHub account than the one Ben invited (run `gh auth status` to check).
- **"I lost the invite email."** Tell Claude your GitHub username. Claude will message Ben to re-send to the right username.

The lesson here isn't "do this perfectly the first time." It's "what does it feel like to break through a wall with Claude's help." Get to the other side, then mark the stage done.

---

## Why this matters beyond the curriculum

Every paid software product you use (Stripe, Vercel, npm, AWS, Slack APIs) has an authentication step that looks roughly like this. The pattern you just learned (install CLI → run `auth login` → browser flow → credentials cached → you're in) is the developer login ritual. You'll see it again. And again.

You also now know that **private repos are normal**. Most real-world engineering happens in them. Companies open-source some things, keep most things private. The skill you just built is the entry ticket to that world.

---

## Optional: go deeper

- Run `gh repo list bnnichol-blip --limit 5` to see other repos in Ben's account you have access to.
- Run `gh api user` to see your own GitHub profile as raw JSON.
- Read [cli.github.com/manual](https://cli.github.com/manual). The gh CLI has dozens of useful subcommands (`gh pr`, `gh issue`, `gh release`, etc.).
