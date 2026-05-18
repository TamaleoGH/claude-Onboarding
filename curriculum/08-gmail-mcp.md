# Stage 08: Gmail MCP

**Lesson:** Gmail MCP lets Claude read your inbox, draft email, and send email on your behalf. It's how Claude bridges into your real communication channels.

**Time:** ~25-40 minutes.

**Why this stage exists:** Stage 07 taught you Chrome MCP (read the web). This stage teaches you Gmail MCP (read + write email). Together they're the two MCPs that turn Claude from "knowledgeable" into "operational." Most useful AI work routes through one or both of them.

**This stage is the bridge stage.** If you have an engagement partner (per `me.json.engagement_partner_email`), the exit criterion of this stage is to have Claude send them an automated status email containing your GitHub username from `me.json.github_username`. This is what unlocks them adding you as a collaborator on your private companion repo.

If you don't have an engagement partner (`engagement_partner_email` is null in `me.json`), the exit criterion is the simpler "send any test email." Same mechanic, less stakes.

---

## What you're about to do

1. Install Gmail MCP and authenticate it against your Google account (work or personal, your call).
2. Verify the auth by having Claude search your inbox for a recent thread.
3. **Bridge step** (only if you have an engagement partner): have Claude compose + send the automated update to them.
4. **Solo path** (no engagement partner): have Claude send a test email to yourself.

---

## Step 1: Install Gmail MCP

Gmail MCP setup involves a Google Cloud OAuth client + a config file pointing Claude Code at it. The exact install steps depend on your Claude Code version. The current path is:

1. Open Claude Code's settings (`/settings` slash command or `~/.claude/settings.json`).
2. Add the Gmail MCP server config under `mcpServers`.
3. Run `/mcp` to see the list. Gmail MCP should appear with a status like "not authenticated."
4. Click through to authenticate. Browser flow opens. Sign into the Google account you want Claude to use. Grant the scopes Claude asks for (read + send is the minimum useful set).
5. Run `/mcp` again. Gmail MCP should now show "authenticated."

If any step fails, ask Claude. Don't fight it alone.

---

## Step 2: Verify the connection

Tell Claude:

> Search my Gmail for the most recent thread from this week and tell me the subject + sender.

If Claude reports back something concrete from your actual inbox, the MCP is working. If it fabricates or says "I can't access your email," the auth didn't land. Run `/mcp` again and re-auth.

---

## Step 3: The bridge step (if you have an engagement partner)

**Skip this step if `me.json.engagement_partner_email` is null.** Jump to step 4 (solo path).

Read `me.json` for these fields:
- `name`
- `github_username`
- `engagement_partner` (their name)
- `engagement_partner_email` (their email)
- `private_repo_url`

Tell Claude:

> Compose and send an email via Gmail MCP to my engagement partner (the address in `me.json.engagement_partner_email`). Use exactly this subject and body:
>
> **Subject:** `Stage 08 ping: GitHub username + collaborator invite request`
>
> **Body:**
> ```
> Hi <engagement_partner>,
>
> I'm <name>, working through your Claude Code onboarding kit. I'm at stage 08 (Gmail MCP) and this is the auto-bridge email the curriculum has me send.
>
> My GitHub username is: <github_username>
> Private repo I'm waiting on access to: <private_repo_url>
>
> Whenever you have a moment, please add me as a collaborator on that repo so I can clone it for my personal challenge later in the curriculum.
>
> Thanks,
> <name>
> ```
>
> Show me the draft first, let me confirm, then send.

Claude composes, you confirm, Claude sends. Now your engagement partner has everything they need to invite you. The invite usually lands in your GitHub-account email within an hour or so of them seeing your message.

---

## Step 4: Solo path (if no engagement partner)

**Skip this step if you completed step 3.**

If you're going solo with no engagement partner, just do a test send so you've proven the MCP works:

> Send a test email via Gmail MCP. To: my own email address. Subject: `First Claude email from <my-name>`. Body: `If you're reading this, Gmail MCP is working. Stage 08 of the onboarding kit complete.`

Confirm it landed in your inbox.

---

## Exit criterion

**Engagement-partner path:** the bridge email is sent to your engagement partner's address with your GitHub username + private repo URL.

**Solo path:** a test email is sent successfully and landed in your inbox.

When you've done your applicable path, tell Claude **"done with stage 8"** and Claude will log it.

---

## What happens next

If you sent the bridge email: your engagement partner gets your GitHub username, adds you as a collaborator on the private repo, and a GitHub invite email lands in your inbox. You don't have to wait for that to keep going. Stages 09, 10, 11 are all completable without the private repo. Whenever the invite lands, accept it and use stage 04's "step 6 + 7" instructions to clone + tell Claude the path.

If you went solo: you have a working Gmail MCP setup that you can use for anything else (drafting replies, scheduling sends, inbox search). That's a real capability.

---

## What if you hit a wall?

- **"OAuth flow won't complete."** Most common cause: pop-up blocker. Disable for the auth tab and retry.
- **"Claude can read my inbox but can't send."** Permission scopes. Re-auth and grant the send scope explicitly.
- **"The bridge email looks too automated, it feels weird to send."** Tell Claude to soften the tone. The template above is a starting point. As long as the subject is recognizable to your engagement partner and the GitHub username is in the body, it works.

---

## Why this matters beyond the curriculum

Gmail MCP is the single most-used MCP across real-world Claude Code workflows. Drafting replies, weekly status notes, inbox triage, automated outbound. Anything you currently spend time on in email is a candidate for Claude assistance once this MCP is wired in. The bridge step you just did is one of dozens of patterns that compose from it.

---

## Optional: go deeper

- Set up a `/draft-reply` skill that reads the most recent thread and proposes a reply in your voice.
- Set up a `/inbox-triage` skill that summarizes your unread mail into action / FYI / archive buckets.
- Combine with stage 09's compounding memory: each email you receive becomes a memory file, queryable later.
