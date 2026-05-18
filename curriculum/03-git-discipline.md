# Stage 03: Git Discipline

**Lesson:** Commit = save. Git is your save-state. You can't break anything that can't be un-broken.

**Time:** ~30 minutes.

**Why this stage exists:** Git is the single biggest psychological unlock in software work. Once you trust that every commit is a save point you can rewind to, you start moving fast. Until you trust it, you tiptoe around every change. This stage gets you to the trust.

This stage covers the local loop only. Push, pull, and GitHub remote workflow live in stage 04.

---

## The mental model

Think of git like the save system in a video game. Every commit is a save point. Every save point is permanent (you can always go back to it). You can branch off a save point, try something stupid, and if it doesn't work, you reload the save and the stupid never happened.

That's it. That's the model. The terminal commands below are just buttons on the controller.

The reason this matters: most people are scared to edit code because they don't trust that they can recover. Once you trust git, that fear goes away. You make a commit. You try something wild. If it breaks, you reset to the commit. Nothing was lost.

---

## The local loop

You're going to:

1. Make a small edit to a file in this repo. The README.md is a safe place to practice. Add your name + today's date to the end.
2. Run `git status`. You'll see the file listed under "modified."
3. Run `git add README.md` to stage your change.
4. Run `git commit -m "first commit from <your name>"`. Type a real message, not just "x."
5. Run `git log`. Your new commit is at the top. Your name is on it.

That's the loop. You'll run it a thousand times. The shape never changes.

**Let Claude do it for you next time.** Once you've felt the loop yourself, you can ask Claude "commit this with a message about what changed" and Claude will run the same commands. The point of doing it manually once is muscle. The point of letting Claude do it after is speed.

---

## The safety net

Two commands worth knowing exist (you don't need to run them today, just know they're there):

- `git diff` shows you what you changed before you commit. Run it whenever you want to remember what you did.
- `git revert <commit-hash>` undoes a commit by creating a new commit that reverses it. Original history stays intact.

Together these mean: you can see what you're about to commit, and you can undo any commit later. The pit of fear that says "what if I break the code" is solved infrastructure. The infrastructure is git.

---

## Windows gotcha

If you're on Windows and using Git Bash, paths with spaces need quotes: `git add "my file.md"`. PowerShell is similar but uses different escape rules. If you hit a "pathspec did not match any files" error, the path is the first thing to check.

---

## Exit criterion

You committed at least one real change to this repo locally. `git log` shows your commit at the top with your name and the message you wrote.

When you've done that, tell Claude **"done with stage 3"** and Claude will log it.

---

## Optional: go deeper

- `git diff` your README change BEFORE you commit. See what git sees.
- Make a second edit, commit it. Now your `git log` has two of your commits.
- Try `git log --oneline`. Same info, denser format. This is what you'll use 90% of the time.
