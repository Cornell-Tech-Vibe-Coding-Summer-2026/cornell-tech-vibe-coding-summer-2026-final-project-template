# Team Repo — Final Project · Ethical Vibe Coding (TECHIE 1121)

This is your **team's shared repository** for the Final Project. Everyone on the team
commits here, so the AI-interaction log and git history reflect the whole team's
work. (Teammate not on the repo yet? Accept the assignment and join your team:
[https://classroom.github.com/a/VTWqWkXg](https://classroom.github.com/a/VTWqWkXg))

**📖 The Final Project brief lives on the course site:**
[Final Project — Benefit Someone Outside the Class](https://vibe-coding-ethics.tech.cornell.edu/instructions.html?file=projects/final/instructions.md&title=Final%20Project)

## Structure

```text
index.html            # your PROJECT SHOWCASE — the one link you submit (fill it in)
code_deliverable/     # your hosted app source goes here
log_deliverable/      # history.md — AI interaction log (Vibe-Trace, automatic)
project-report.md     # your team report — fill in the provided template
user-test.md          # the full user-testing writeup (Week 3 Mon + Tue)
presentation/         # slides + demo video for Thu, Jul 30
deadline.json         # due date
```

## Before you start

1. **Add every team member as a collaborator** and make sure everyone commits at
   least once — rotate who drives the AI.
2. **Vibe-Trace is pre-configured** for all supported tools (`AGENTS.md`,
   `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, Cursor/Windsurf
   rules). Whenever your AI edits `code_deliverable/`, it must log to
   `log_deliverable/history.md`. **Check that the log is actually filling up** —
   nudge your tool with "log that to history.md" if it forgets.
3. **Hosting:** GitHub Pages — repo *Settings → Pages → source: GitHub Actions*
   (the deploy workflow is included). Your app then lives at
   `https://cornell-tech-vibe-coding-summer-2026.github.io/<this-repo-name>/code_deliverable/`.
   Framework apps (React/Vue/Next) can use Vercel instead — connect the repo for auto-deploy.

## Run & test locally

- **Static app:** `npm run dev` → open [http://localhost:8000](http://localhost:8000).
  (No install needed — it uses Python's built-in server.)
- **Framework app:** work inside `code_deliverable/` as usual (`npm install`, `npm run dev`).
- **Check the deploy before pushing:** `npm run test:build` runs the same build
  script GitHub Pages uses, into `_site/` — if it passes locally, the deploy will pass.

## The report

`project-report.md` is pre-seeded with the template. It requires:
- your team roster (every member's name + GitHub handle),
- the **full user-testing writeup** in `user-test.md` (usability round Mon 7/27, values round Tue 7/28), summarized in the report,
- your **presentation materials** in `presentation/` (slides + a short demo video as backup),
- the team ethical reflection (**human-written**),
- an **individual reflection from every member** on collaborating with human
  teammates and collaborating with AI (**human-written**).
