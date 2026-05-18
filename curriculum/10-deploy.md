# Stage 10: Deploy

**Lesson:** Vercel from a GitHub repo. Deploys-as-publishing. Your artifact goes live.

**Time:** ~25 minutes.

**Status:** STUB. Full content drafts in a future session with Ben.

## The short version

You wrote something. You committed it. You pushed it. Now you make it live on the internet.

Vercel watches a GitHub repo. New commit on the main branch → Vercel rebuilds → new URL serves the latest version. Zero-config for static sites.

You're going to:

1. Create a one-page HTML file in your repo (`hello.html` in the root is fine. Title + your name + "It works.").
2. Connect the repo to Vercel (instructions in full version).
3. Push the HTML file. Watch Vercel deploy.
4. Open the URL. Verify it returns your page.

## Exit criterion

You pushed an HTML file. Vercel deployed it. The URL returns a real page (HTTP 200, your content visible).

When you've done that, tell Claude **"done with stage 10"** and Claude will log it.

## What's coming in the full version

- Vercel CLI vs web UI (web UI is fine for v0.1)
- Private deploys (password-gated, or behind Vercel auth)
- Custom domains (when you want yourname.com instead of yourname.vercel.app)
- Preview deploys (every PR gets its own URL)
- The deploy-verification habit (`curl` the URL after every push to confirm 200)
- When NOT to use Vercel (anything with a backend that needs a real server)
