# Stage 10: Deploy

**Lesson:** Vercel from a GitHub repo. Deploys-as-publishing. Commit triggers rebuild, URL serves the latest version.

**Time:** ~30 minutes.

**Why this stage exists:** You've been writing files locally for 9 stages. This stage takes what you've built and puts it on the public internet. Specifically: you're going to ship a one-page graduation page that captures what you learned + the skills you built, in a form you'd actually share on LinkedIn.

The graduation page is a real artifact. It markets you as a Claude Code adopter. It also markets the kit you're walking through. If you share the URL and someone clicks, they land in a frame that explains how you got here.

---

## How Vercel works

Vercel watches a GitHub repo. New commit on the main branch → Vercel rebuilds → new URL serves the latest version. Zero config needed for static HTML.

The mechanics:
1. You push your repo (or a separate deploy repo) to GitHub. It's already there from stage 04.
2. You connect Vercel to that repo (web UI flow, takes 90 seconds).
3. Every `git push` from now on triggers a deploy.
4. The URL is `<your-project-name>.vercel.app` by default. Custom domains are a paid feature, ignore for now.

---

## Build it: the graduation page

### Step 1: Write `graduation.html`

In the repo root, create `graduation.html`. Paste this template, then customize the bracketed sections with your actual content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Your Name]. Claude Code Graduate</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      max-width: 720px;
      margin: 4rem auto;
      padding: 0 1.5rem;
      line-height: 1.6;
      color: #1a1a1a;
    }
    h1 { font-size: 2rem; margin-bottom: 0.5rem; }
    h2 { font-size: 1.25rem; margin-top: 2rem; }
    .lede { font-size: 1.1rem; color: #555; }
    .skill-grid { display: grid; grid-template-columns: 1fr; gap: 0.75rem; margin: 1rem 0; }
    .skill { padding: 0.75rem 1rem; background: #f5f5f5; border-radius: 6px; }
    .skill-name { font-family: ui-monospace, monospace; font-weight: 600; }
    code { background: #f5f5f5; padding: 0.1rem 0.3rem; border-radius: 3px; font-size: 0.9em; }
    a { color: #0066cc; }
    footer { margin-top: 3rem; padding-top: 1.5rem; border-top: 1px solid #eee; color: #888; font-size: 0.9rem; }
  </style>
</head>
<body>

  <h1>[Your Name]. Claude Code Graduate.</h1>
  <p class="lede">As of <strong>[today's date]</strong>, I'm fluent in Claude Code. Here's what I built getting here.</p>

  <h2>The kit</h2>
  <p>
    I walked through <a href="https://github.com/bnnichol-blip/claude-onboarding">Ben Nichol's Claude Code onboarding kit</a>.
    11 stages, ~6 hours of work, end-to-end fluency.
  </p>

  <h2>Skills I built</h2>
  <div class="skill-grid">
    <div class="skill">
      <div class="skill-name">/wrap</div>
      <div>End-of-session summary. Three questions, saves to dated markdown.</div>
    </div>
    <!-- Add any others you built during the curriculum or in the "optional: go deeper" sections -->
  </div>

  <h2>Hooks I wired</h2>
  <ul>
    <li><strong>SessionStart hook:</strong> reads the most recent wrap file and surfaces it on every new Claude session. No more amnesia between days.</li>
    <!-- Add others if you built them -->
  </ul>

  <h2>The memory pattern</h2>
  <p>
    Wraps are chronological. Memory is structured. I keep typed files for the
    people I work with, the projects I'm running, the decisions I've made, and
    the concepts I keep re-deriving. Claude reads them at session start.
    My future Claude wakes up already knowing what mattered yesterday.
  </p>

  <h2>What I'm building next</h2>
  <p>[One paragraph about whatever you're going to do with Claude Code now that you have the muscle. Be honest. "Still figuring out the first project" is fine.]</p>

  <footer>
    Built with <a href="https://claude.com/code">Claude Code</a>.
    Onboarded via <a href="https://github.com/bnnichol-blip/claude-onboarding">Lefty and Writey LLC</a>.
  </footer>

</body>
</html>
```

Edit the bracketed parts: your name, the date, your "what I'm building next" paragraph. Add any extra skills or hooks you wrote in the "go deeper" sections of earlier stages.

### Step 2: Commit + push the file

```
git add graduation.html
git commit -m "Add graduation page"
git push
```

The push lands on your fork (or branch) on GitHub. If you don't have push access to the main repo, push to your own fork. Either way, the file is now on GitHub.

### Step 3: Connect Vercel

1. Go to [vercel.com](https://vercel.com) and sign in. The free hobby tier is enough.
2. Click **Add New** > **Project**.
3. **Import Git Repository.** Find your fork or repo of `claude-onboarding`. Vercel will ask for GitHub access if it's your first time.
4. **Project name:** something memorable. `<yourname>-claude-grad` is fine.
5. **Framework preset:** "Other" (static site, no framework).
6. **Root directory:** leave at default (the repo root).
7. **Deploy.** Wait ~60 seconds.

Vercel returns a URL like `<your-name>-claude-grad.vercel.app`.

### Step 4: Visit the URL

Open `<your-vercel-url>/graduation.html` in a browser. Your page should load.

If you get a 404 or weird build error, check:
- Did you actually commit + push the file (run `git status` to verify clean working tree).
- Is the path correct (file is at the repo root, not nested in a folder).
- Did the build succeed in Vercel's UI.

### Step 5: Verify with curl (optional but satisfying)

In your terminal:

```
curl -s -o /dev/null -w "%{http_code}\n" https://<your-vercel-url>/graduation.html
```

Should return `200`. Anything else means it didn't deploy cleanly.

---

## Exit criterion

- `graduation.html` exists in the repo with your real content.
- The file is committed AND pushed to GitHub.
- Vercel is connected to the repo.
- The graduation page loads at a real Vercel URL.
- HTTP curl check returns 200.

When you've done that, tell Claude **"done with stage 10"** and Claude will log it.

---

## Why this matters

You just shipped something to the public internet. That's the actual deploy loop:
1. Write a file locally.
2. Commit it.
3. Push it.
4. A service somewhere builds + serves it.
5. The world can see it.

Every modern web project on the planet uses some version of this loop. Vercel, Netlify, Cloudflare Pages, GitHub Pages, AWS Amplify, Firebase Hosting. Pick your preferred flavor. The mechanics are identical.

Beyond the curriculum: once you have a deployed-from-git pipeline, every artifact you build in Claude Code can be a public page with the same loop. Dashboards, research reports, marketing pages, internal tools. The barrier to publishing is now near-zero.

---

## Optional: go deeper

- Custom domain: register a domain ($10/year somewhere), point its DNS at Vercel, your graduation page lives at `<yourdomain>.com` instead of `*.vercel.app`.
- Multi-page site: add a second HTML file. Vercel serves it at `/<filename>` automatically.
- Build a `/deploy-check` skill that runs the curl check after every push. Hooks could fire it on PostToolUse(`git push`).
- Look at Vercel's analytics tab to see who visits. (Spoiler: shares of the graduation page on LinkedIn drive most traffic.)
