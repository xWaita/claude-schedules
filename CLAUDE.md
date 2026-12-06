# claude-schedules

> Self-describing: fold future learnings into this file directly — never into Claude memory (memory does not transfer between machines). Keep it generic, concise, well-structured.

Public repo of Claude Code cloud scheduled tasks, the project skills they run, and their output: static HTML served by GitHub Pages from `main` at the repo root (https://xwaita.github.io/claude-schedules/). Each run clones the latest `main`, so anything merged to `main` (skill changes, page design, the procedures below) applies from the next run on.

## Layout

- `index.html`: hand-written hub landing page, one card per schedule linking to `<schedule>/`.
- `.claude/skills/<skill>/`: the skills the schedules run.
- `<schedule>/`: one folder per schedule's output. Its top level holds only the schedule's landing page `index.html`, one folder for the dated entries (for example `market-wrap/wraps/`) and, once one is needed, `assets/`: small hand-made files its pages share (logos, favicon).

## Rules

- A schedule writes only inside its own `<schedule>/` folder. Generated files are never hand-edited: change the skill or template that produces them.
- Version control: a schedule commits only small text it generates: HTML, JSON, Markdown. Never commit generated files that version control handles badly: images, screenshots, rendered charts, PDFs, archives, databases, large raw data dumps. Put a chart in the page as inline SVG or HTML. `.gitignore` enforces the binary list, with `<schedule>/assets/` exempt. Add an asset under a new name rather than editing it, so published entries keep looking as they did.
- Published entries are snapshots: each page inlines its CSS and is never re-rendered, so the structure within an entry can change freely between runs. The schedule's landing page must still list older entries whose structure differs.
- All links are relative, because Pages serves the site under `/claude-schedules/`.
- Adding a schedule means adding: its skill, its output folder, a hub card in `index.html`, and a row plus a procedure in Schedules below.

## Schedules

Manage them at https://claude.ai/code/routines, where each routine is named after its schedule. Routine settings (model, environment, prompt) live there, not here. A routine's prompt only points at its procedure below, so the procedure can change without editing the routine.

| Schedule | Cron |
|---|---|
| market-wrap | `CRON_TZ=America/New_York 30 17 * * 0-5` (Sun–Fri 17:30 New York, DST-aware) |

### market-wrap procedure

1. Invoke the `market-wrap` skill with base dir `market-wrap`. It writes `market-wrap/wraps/<date>/` and rebuilds the archive page `market-wrap/index.html`.
2. If the skill failed or `render` never succeeded, commit nothing and end with the error.
3. `git add market-wrap && git commit -m "market-wrap: <date>"`, then `git pull --rebase origin main && git push origin main`. If the push is rejected, repeat the pull and push once.
4. End with the skill's report as the summary, then the pushed commit's SHA. The very last line is the wrap's published URL alone: `https://xwaita.github.io/claude-schedules/market-wrap/wraps/<date>/`. Pages deploys about a minute after the push, so the URL can 404 briefly.
