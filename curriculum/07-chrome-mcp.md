# Stage 07: Chrome MCP

**Lesson:** Chrome MCP lets Claude drive a real browser. Read pages, fill forms, screenshot, navigate. It's how Claude touches the parts of the web that aren't accessible via simple HTTP requests.

**Time:** ~30 minutes.

**Why this stage exists:** You've used skills (you-fired) and hooks (event-fired). MCPs are the third class of Claude Code extension. Each MCP adds a set of tools Claude can use. Chrome MCP is the most-visible first MCP because the result is obvious: a Chrome window opens, Claude does something to it, you watch it happen on screen.

By the end of this stage, Claude will read a page that's not accessible to plain HTTP fetches (an auth-gated LinkedIn profile) and summarize it back to you. That capability is the difference between "Claude can read the internet" and "Claude can read the web you use every day."

---

## Chrome MCP vs WebFetch

Claude Code already has a `WebFetch` tool that grabs URLs and returns text. So why do you need Chrome MCP?

Three reasons:

1. **Auth-gated pages.** WebFetch can't see anything behind a login. Chrome MCP can use the cookies in your active browser session.
2. **JavaScript-heavy pages.** Most modern web apps render content via JS after the page loads. WebFetch sees only the initial HTML (often near-empty). Chrome MCP sees the rendered DOM after JS runs.
3. **Interactive work.** Filling forms, clicking buttons, scrolling to load more content. WebFetch can't. Chrome MCP can.

The rule: if you can copy-paste content from the page into a text file using just your eyes and a browser, Chrome MCP can read it. If the page requires JS to render OR a login to access, you need Chrome MCP and not WebFetch.

---

## Build it: install + verify + read

### Step 1: Install Chrome MCP

Chrome MCP is a Chrome extension plus a config line in Claude Code settings. Setup involves three pieces:

1. **Install the Chrome extension.** Search Chrome Web Store for "Claude in Chrome" or visit the official install link in [Claude Code docs](https://docs.claude.com/en/docs/claude-code). Add the extension, pin it to your toolbar.
2. **Connect the extension to Claude Code.** The extension UI walks you through the connection step. The first time, it'll generate an MCP config snippet to paste into your settings.
3. **Add the MCP config to Claude Code.** Open `.claude/settings.local.json` or your user-level `~/.claude/settings.json` and add the snippet under `mcpServers`. Restart Claude.

Run `/mcp` in Claude. You should see Chrome MCP listed. Status should be "connected" or "running."

### Step 2: Verify with a simple read

Tell Claude:

> Open a new tab in Chrome and navigate to https://anthropic.com. Read the page and tell me what the top-of-page headline is.

If Claude reports back a real headline from anthropic.com (not fabricated), Chrome MCP is working.

If Claude says "I can't access Chrome" or it returns something weird, the connection isn't live. Check:
- Is the Chrome extension installed AND pinned to your toolbar?
- Is the extension's tab-group active? Look for the "Claude is active in this tab group" banner in Chrome.
- Did you restart Claude Code after editing settings?

### Step 3: The real read (auth-gated page)

Now do something WebFetch can't. Tell Claude:

> Open my LinkedIn profile in Chrome (I'm already logged in). Read the page and summarize what it currently says about me: headline, current role, top 3 most recent posts.

Two things should happen:
1. Chrome navigates to LinkedIn (already logged into your session, so the profile loads with your authenticated view).
2. Claude reads the rendered DOM, extracts the headline + role + recent posts, and reports back.

The output should be specific. Real headlines. Real role. Real post text. Not "I see a profile that mentions experience." If it's that vague, Claude isn't actually reading the page, it's hallucinating.

**LinkedIn-specific gotcha:** LinkedIn is JS-heavy and slow to load on first hit. If Claude reports the page is mostly empty, ask Claude to wait 5 seconds and try again, then scroll to trigger lazy-loaded content.

---

## Exit criterion

Claude successfully read a real auth-gated web page via Chrome MCP and reported back specific content from that page. Verify the content matches what you see when you visit the page yourself. No fabrication, no vague summaries.

When you've done that, tell Claude **"done with stage 7"** and Claude will log it.

---

## When to reach for Chrome MCP

Common use cases the moment you've got it wired:

- **Reading dashboards** behind a login (Stripe, Vercel, Mixpanel, internal admin panels).
- **Auditing public-facing pages you own** (your own LinkedIn, your company website, your portfolio).
- **Competitive scans** (read N competitor pages, extract the same fields from each, compare).
- **Filling forms** (job applications, contact-us forms, invite-acceptance flows).
- **Watching for changes** (re-read the same page on a schedule, alert when something changes).

The boss-move pattern lives in stage 11: spawn N parallel Chrome MCP reads across competitor sites, each summarizing one site, then a synthesizer combines them into a competitive-intel brief. That's the engine behind real-world Claude Code research workflows.

---

## Watch-outs

- **Cookie popups + interstitials block screenshots.** If Claude says a screenshot timed out, the page is probably showing a cookie banner. Have Claude click "Accept" (or close the popup with `X`) before reading.
- **LinkedIn personal profiles read faster than LinkedIn company pages.** Company pages are screenshot-timeout-prone. Use `get_page_text` (the text extractor) instead of full screenshots on company pages.
- **Chrome MCP uses a separate Chrome profile from your everyday Chrome.** If you sign into accounts in your normal Chrome, those auth cookies don't automatically propagate. You may need to sign in once inside the MCP-controlled Chrome window (the one with "Claude is active in this tab group" banner). After that, the auth persists across sessions.
- **Never click "Delete" or "Send" buttons without explicit Ben-style confirmation.** Chrome MCP can do real damage. Treat it like you'd treat letting an intern drive your browser.

---

## Exit criterion (restated)

You read a real page via Chrome MCP. The page required login (or JS rendering) to display correctly. Claude reported back specific, accurate content. You verified by viewing the page yourself.

---

## Optional: go deeper

- Have Claude navigate to your engagement partner's most recent LinkedIn post and summarize it. (If they don't post much, pick someone you actually want to learn from.)
- Build a `/scan-page` skill that takes a URL as argument and outputs a structured summary (headline, key claims, sentiment, links to follow). You'll fire it dozens of times once it exists.
- Read the [Chrome MCP docs](https://docs.claude.com/en/docs/claude-code) for the full tool list. Notable ones beyond `get_page_text`: `find` (locate elements by description), `computer` (click/type at coordinates), `read_console_messages` (debug a page's JS errors).
