# Affiliate site — operating repository

A small, honest affiliate site run by one person on **under 5 hours a week** and a
**~$25/year** budget. This repo holds the operating system: the rules, the brief, the
decision log, and the phase prompts. The site itself is not built yet.

## Status

**Phase 0 — scaffolding complete. Phase 1 blocked.**

Phase 1 (niche research) cannot start until the operator answers §3 of
[`docs/00-brief.md`](docs/00-brief.md) — see [H-001](docs/human-queue.md). At this time
budget the niche has to be one where existing knowledge supplies the first-hand
originality for free, so that answer is a genuine prerequisite rather than a formality.

## Where things are

| Path | What |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Standing rules. Loads automatically every session. |
| [`docs/00-brief.md`](docs/00-brief.md) | Constraints, targets, kill criteria, phase plan |
| [`docs/human-queue.md`](docs/human-queue.md) | Things only the operator can do |
| [`docs/decisions/`](docs/decisions/) | Decisions that would be expensive to reverse |
| [`prompts/`](prompts/) | One small prompt per phase — paste at session start |

## The three constraints that shape everything

1. **Under 5 hrs/week** → 1–2 original pages per month, so each has to earn its place.
2. **Google's scaled-content-abuse policy is method-agnostic.** Affiliate sites were the
   hardest-hit category in the March 2026 core update. No money page ships without a
   first-hand artifact, and the operator reads every page before it publishes.
3. **Attribution requires subIDs.** Without a unique ID passed to the network and read
   back off the commission report, click and revenue data cannot be joined and every
   conversion conclusion is unfounded.

## Stack

GitHub (source) → Cloudflare Pages (hosting, redirects, Turnstile) → Google Sheets
(six tabs) → Apps Script (form intake, notifications, reports) → Brevo (email) →
GA4 + Search Console (consent-gated).

Rationale for the non-obvious choices is in [`docs/decisions/`](docs/decisions/).
