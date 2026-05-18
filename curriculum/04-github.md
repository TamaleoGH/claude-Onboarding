# Stage 04: GitHub

**Lesson:** GitHub is git's social layer. The developer's frontdoor. Authentication, private repos, the gh CLI.

**Time:** ~30-60 minutes (longer if you don't have a GitHub account yet and your engagement partner needs to send a collaborator invite).

**Why this stage exists:** Stage 03 was local-only git. This stage adds the network. You'll learn how developers actually move code between machines, prove who they are to a remote server, and access private resources. By the end of this stage, you'll have an authenticated `gh` CLI ready to talk to GitHub.

**Branch in this stage:** if your `me.json` has a `private_repo_url`, you'll also clone that companion repo and store its absolute path. If `private_repo_url` is `null`, skip the clone steps and finish the stage at gh-CLI auth. Either path is valid.

---

## What you're about to do

1. Create a GitHub account if you don't have one.
2. (If you have a private companion) Send your username to your engagement partner so they can invite you.
3. Install + authenticate the `gh` CLI (GitHub's command-line tool).
4. (If you have a private companion) Accept the collaborator invite when it arrives.
5. (If you have a private companion) Clone the private repo to your machine and tell Claude the path.

This is the workflow real developers use every day. It's also one of the highest-friction first-time experiences in software. Walk through it once with Claude as your guide, and the wall is gone forever.

---

## Step 1: GitHub account

If you don't have one, this is the moment.

**If you already have a GitHub account:** sign in at [github.com](https://github.com). Note your username. Skip to step 2.

**If you don't:** open [github.com](https://github.com) and click Sign Up. The flow:

1. Enter an email address (work or personal, either is fine).
2. Create a password.
3. Pick a username. Use real-name-ish or something memorable. It will be public-ish. You can change it later if you hate it.
4. Verify your email (check inbox, click the link).
5. **Skip everything else they try to upsell you on.** No Copilot subscription. No team setup. No SSH keys. No 2FA right now. Get into the dashboard and stop there. You can come back to harden the account later.

That's the account. 90-120 seconds of work.

**Tell Claude:** "My GitHub username is `<your-username>`." Claude updates `me.json` with `github_username`.

---

## Step 2: (Conditional) Send your username to your engagement partner

**Skip this step if `me.json.private_repo_url` is `null`.** You're going solo. Jump to step 3.

If you DO have a private companion repo, your engagement partner needs your GitHub username to add you as a collaborator. The kit will do this automatically in stage 08 (when you set up Gmail MCP and Claude can send mail on your behalf). For now, you have two options:

- **Wait until stage 08** and let the automation handle it. The clone happens later in this stage or in stage 11, whenever the invite lands. You can finish stages 05-07 in the meantime.
- **Or message them directly now** (Slack, iMessage, email, whatever) with your GitHub username. Faster turnaround. The kit doesn't care which path you pick.

---

## Step 3: Install gh CLI

The `gh` command is GitHub's official command-line tool. It handles auth, repo cloning, PRs, all of it. Install instructions:

- **macOS:** `brew install gh`
- **Windows:** `winget install --id GitHub.cli` (or download from [cli.github.com](https://cli.github.com))
- **Linux:** see [cli.github.com](https://cli.github.com)

After install, run `gh --version` to confirm it's there.

---

## Step 4: Authenticate gh CLI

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

## Step 5: (Conditional) Accept the collaborator invite

**Skip this step if `me.json.private_repo_url` is `null`.**

When the GitHub invite email lands (from `noreply@github.com`, may be in spam), click the link, click Accept. You now have read access to the private repo.

**If 30+ minutes pass and no email after you've sent your username:** tell Claude. Claude will follow up with your engagement partner to verify the invite was sent to the right username.

---

## Step 6: (Conditional) Clone the private companion repo

**Skip this step if `me.json.private_repo_url` is `null`.**

Read `me.json` to get the value of `private_repo_url`. It'll look like `username/repo-name`.

Decide where on your machine you want it. Anywhere is fine. A common choice is your `Desktop/` folder.

```
cd ~/Desktop
gh repo clone <private_repo_url>
```

(On Windows, swap `~/Desktop` for `C:\Users\<your-name>\Desktop` or just `Desktop` if you're already in your home directory.)

After it finishes, a new folder with the repo name exists. Don't open the challenge files yet. House rules: no peeking, even at your own. The curriculum will route you there after stage 11.

Get the **absolute path** of that folder. On macOS/Linux: `cd <repo-name> && pwd`. On Windows PowerShell: `cd <repo-name>; (Get-Location).Path`. Copy the result.

---

## Step 7: (Conditional) Tell Claude where you cloned it

**Skip this step if `me.json.private_repo_url` is `null`.**

Switch back to the terminal where Claude is running. Tell it:

> I cloned the companion repo to `<paste-absolute-path>`.

Claude updates `me.json.challenge_path` with that absolute path. From stage 11 forward, when you finish the curriculum, Claude knows where to find your personal challenge.

---

## Exit criterion

**Solo path** (`private_repo_url` is null):
- You have a GitHub account.
- `gh auth status` shows you're logged in.
- `me.json.github_username` is set.

**Companion path** (`private_repo_url` is set):
- Everything in the solo path PLUS:
- The collaborator invite is accepted.
- The private repo is cloned somewhere on your machine.
- `me.json.challenge_path` is the absolute path of that clone.

When you've done your applicable criteria, tell Claude **"done with stage 4"** and Claude will log it.

---

## What if you hit a wall?

Some of these steps are surprisingly fiddly the first time. Don't push through alone. Ask Claude. Specifically:

- **"`gh` command not found after install."** Path issue. Tell Claude your OS and Claude will help fix it.
- **"Auth browser flow timed out."** Common. Run `gh auth login` again.
- **"Permission denied when I clone."** Either the invite hasn't been accepted yet (check email), or your local gh is logged in as a different GitHub account than the one your engagement partner invited (run `gh auth status` to check).
- **"I lost the invite email."** Tell Claude your GitHub username. Claude will help follow up with whoever sent you here.

The lesson here isn't "do this perfectly the first time." It's "what does it feel like to break through a wall with Claude's help." Get to the other side, then mark the stage done.

---

## Why this matters beyond the curriculum

Every paid software product you use (Stripe, Vercel, npm, AWS, Slack APIs) has an authentication step that looks roughly like this. The pattern you just learned (install CLI → run `auth login` → browser flow → credentials cached → you're in) is the developer login ritual. You'll see it again. And again.

You also now know that **private repos are normal**. Most real-world engineering happens in them. Companies open-source some things, keep most things private. The skill you just built is the entry ticket to that world.

---

## Optional: go deeper

- Run `gh api user` to see your own GitHub profile as raw JSON.
- Run `gh repo list <username> --limit 5` to see public repos in any account.
- Read [cli.github.com/manual](https://cli.github.com/manual). The gh CLI has dozens of useful subcommands (`gh pr`, `gh issue`, `gh release`, etc.).
