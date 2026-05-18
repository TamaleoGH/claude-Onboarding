# Stage 07: Chrome MCP

**Lesson:** MCPs are external superpowers. Chrome MCP lets Claude drive a browser.

**Time:** ~30 minutes.

**Status:** STUB. Full content drafts in a future session with Ben.

## The short version

MCP = Model Context Protocol. It's the standard way Claude Code talks to external tools (Chrome, Gmail, Slack, your filesystem, a database). Each MCP server adds a set of new tools Claude can use.

Chrome MCP is the most-fun first MCP because the result is obvious: Claude opens a Chrome tab, reads a page, screenshots, fills out a form, all visible to you on screen.

You're going to:

1. Install Chrome MCP (instructions in the full version. Usually a Chrome extension + a config line).
2. Verify connection with a simple test (have Claude open google.com and report what's on the page).
3. Have Claude read your own LinkedIn page and summarize it.

## Exit criterion

Claude successfully read a real webpage via Chrome MCP and reported back something concrete from the page (not fabricated).

When you've done that, tell Claude **"done with stage 7"** and Claude will log it.

## What's coming in the full version

- Chrome MCP install (per OS)
- Tab management (Claude needs to know which tab to act on)
- Common gotchas (cookie popups, screenshot timeouts on SPA-heavy pages)
- When to use Chrome MCP vs WebFetch (Chrome for auth-gated content, WebFetch for public reads)
- The boss-move pattern: parallel Chrome MCP reads across competitor sites for a competitive-intel briefing
