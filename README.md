# Affiliate site — operating repository

A small, honest affiliate site run by one person on **under 5 hours a week** and a
**~$25/year** budget. This repo holds the operating system: the rules, the brief, the
decision log, and the phase prompts. The site itself is not built yet.

## Status

**Phase 2 complete — gate not yet cleared. Phase 3 blocked on H-013.**

Niche chosen: **clinical equipment and ergonomics for practising dentists**. The operator
is a dentist and oral surgeon of eleven years, which is the asset the whole strategy turns
on.

[`docs/02-approval-path.md`](docs/02-approval-path.md) found that **no loupe manufacturer
runs an affiliate programme**, so the strategy now separates the traffic layer (ergonomics
and magnification, where the operator's experience is irreplaceable) from the money layer
(B2B software with recurring commissions, plus accessories). Recurring beats one-off here,
so this is arguably a better outcome than the original thesis.

Blocked on [H-013](docs/human-queue.md): whether the operator can access a bank account
outside the Pacific. That single answer decides whether commissions can be received at all.

## Where things are

| Path | What |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Standing rules. Loads automatically every session. |
| [`docs/00-brief.md`](docs/00-brief.md) | Constraints, targets, kill criteria, phase plan |
| [`docs/human-queue.md`](docs/human-queue.md) | Things only the operator can do |
| [`docs/decisions/`](docs/decisions/) | Decisions that would be expensive to reverse |
| [`docs/01-research.md`](docs/01-research.md) | Phase 1: niche scoring and recommendation |
| [`docs/02-approval-path.md`](docs/02-approval-path.md) | Phase 2: payout, regulator, programme gates |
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
