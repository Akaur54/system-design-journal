# System Design Journal

A system design interview journal: 31 classic problems grouped by pattern, full write-ups with step-through architecture diagrams, your own notes for each of the 8 interview steps, and timed spaced-repetition revision.

**Live site:** https://akaur54.github.io/system-design-journal/

## What's on the site

- **Topics** (home): 9 patterns (read-heavy & caching, building blocks, feeds & fan-out, real-time, location, search, media, transactions, pipelines), each with a "spot it" hint, a "reach for" line, progress, and its problems. Tap a circle to mark a design done.
- **Problem pages:** the interview prompt and what makes it hard. Nine problems have full write-ups: a key idea, a simple design and the one that scales (each with a diagram you step through request by request), the 8 steps worked through, and a quick quiz. Every problem has a notes box per step for your own design.
- **Revise:** pick a topic and get its most overdue design. Redesign it against a timer (Easy 30 / Medium 45 / Hard 60 min), then rate yourself. The gap grows 1 → 3 → 7 → 14 → 30 → 60 days, with at most 4 reviews on any one day.
- **History:** every timed attempt, average time per topic, and a backup box.
- **i button** (top right): latency numbers and back-of-envelope maths, the 8-step script with timings, a scaling playbook, and a building-blocks table.

## Turning on the site (one time)

1. **Settings → General → Danger Zone → Change visibility → Public.** (GitHub Pages is free only for public repos.)
2. **Settings → Pages → Build and deployment:** Source **Deploy from a branch**, Branch **main**, folder **/ (root)**, then **Save**.
3. After a minute or two the site is live at the address above.

## Your progress

Ticks, notes and attempts save in your browser (localStorage). To move them to another browser or device: **History → Backup → Copy**, then on the other device paste into the same box and press **Import pasted JSON**.

## Adding a write-up

Everything lives in `index.html`. Problems are listed in `TOPICS` and `BRIEF`; full write-ups are entries in `W`, keyed by the problem's slug (copy an existing one such as `"url-shortener"` as a template). A diagram is a list of nodes `[id, label, sub-label, kind, column, row]` (kinds: `c` client, `s` service, `d` data store, `q` queue, `x` external), edges like `"app<>db"`, and steps `["app>db db>app", "what happens"]`.

## Run locally

Open `index.html` in a browser; it has no build step and no data files.
