# Quackathon (Produck) — 24-hour build

Solo entry for the Quackathon by Produck, 29 Dec 2026 20:00 IST → 30 Dec 2026 20:00 IST.

> Status: **plan only.** No project code is written before kickoff (the rules say "Fresh: start at kickoff").
> The theme is drawn live at 20:00 with `/draw-theme`; this README is rewritten for the product after that.

## The rules that matter (from hack.produck.dev/quack)

| Item | What it says |
|---|---|
| Window | Kickoff 29 Dec 20:00 IST on Google Meet (link in the 29 Dec acceptance email); submissions lock **30 Dec 20:00 IST** on the dot |
| Build | Any software around the drawn theme, with Claude Code or Codex **plus the Produck plugin** |
| Submit (on the Produck site) | Public GitHub repo · demo video ≤ 3 min · short write-up (what it does + how Produck was used) · deployed URL (optional) |
| Judging | 1) Product quality (works, useful, built well, polished, fast) · 2) Verified build trace (plugin paired, theme drawn, `produck check` passing) · 3) Reuse lift (Produck replay vs cold run: pass rate, turns, time) |
| Bonuses | Network impact (other teams reuse our captured workflows → AirPods prize) · Day-7 retention (`/find-workflow` or a replay on a real repo the week after) |
| Other prizes | ₹25k / ₹15k / ₹10k for top 3, ₹5k goodies for best X post, 1 month Produck Pro for every submitter |
| Results | By 6 Jan 2027 |

## Plan

### Before 20:00
1. Produck account (Sign in with GitHub) and team on the dashboard — done by the owner.
2. Install the Produck Claude Code plugin **in this project folder only** (local scope), approve the computer link, confirm the MCP tools load.
3. Prepare a 10-minute idea-scoring sheet (below) and the hosting path (GitHub Pages via Actions).

### 20:00 – 21:00 · Draw and decide
- Run `/draw-theme`, read the theme and its starter workflows.
- Score 3 ideas /100 on the judging weights below (risk-adjusted for 24 h solo) and pick one.
- Pick ideas whose steps match the theme's starter workflows, so replays give real reuse lift.

### Tiered build (a complete entry exists by the halfway mark)
| Tier | By | Goal |
|---|---|---|
| T1 | 30 Dec 02:00 | Thin end-to-end slice deployed on GitHub Pages; first starter workflow replayed; `produck check` green |
| T2 | 30 Dec 10:00 | Core features, tests, E2E check in CI; capture 2-3 clean, general workflows with `/save-workflow` |
| T3 | 30 Dec 15:00 | Polish, speed, empty/error states; reuse-lift numbers measured (cold vs replay) and written down |
| Ship | 30 Dec 18:30 | Video (≤ 3 min), write-up, README, final `produck check`; owner clicks Submit before 19:30 |

### Idea scoring sheet (fill at 20:00)
| Criterion | Weight (assumed, equal-ish) | Idea A | Idea B | Idea C |
|---|---|---|---|---|
| Product quality: works, useful, polished, fast | 40 | | | |
| Build trace: uses the drawn theme + starter workflows, checks pass | 30 | | | |
| Reuse lift + network impact: steps others will replay | 20 | | | |
| 24 h solo risk (lower risk = higher score) | 10 | | | |

### Produck evidence to keep (judged on proof)
- `produck check` output after each tier, saved in `notes/trace/`.
- Which workflows were replayed vs written cold, with pass rate, turns and time for each.
- Workflows captured and saved to the network (names + what they do), so other teams can reuse them.

## Honesty rules for this repo
- No claim, number or feature goes in the README, write-up or video before it is true.
- Reuse-lift numbers come from measured runs only.
