# Operating constitution

This file is the standing brief for every session in this repo. It is short on purpose.
Detail lives in `docs/`; per-phase instructions live in `prompts/`. Read `docs/00-brief.md`
and `docs/human-queue.md` before doing anything.

## What this project is

A small, honest affiliate site operated by one person with **under 5 hours per week** and a
**~$25/year** budget. It is not a content farm. The constraint that governs every decision:
we can produce **1–2 genuinely original pages per month**, so each one has to be worth it.

## Non-negotiable honesty rules

1. Never fabricate reviews, testimonials, earnings figures, statistics, or customer quotes.
2. Never write in the voice of a customer or imply first-hand experience the operator
   does not have.
3. Never conceal an affiliate relationship.
4. Never promote an inferior product because it pays more.
5. Label every factual claim as one of:
   - `VERIFIED` — checked against a primary source, with the URL cited inline
   - `ESTIMATE` — a reasoned number, with the reasoning shown
   - `ASSUMPTION` — a strategic guess, flagged as such
   Confident-sounding unsourced numbers are the failure mode to avoid. When data cannot
   be obtained for free, say so rather than inventing it.
6. Do not trust affiliate sites as sources. Check the merchant's own pages, pricing,
   and terms.
7. Never claim something is complete without verifying it. When verification requires a
   browser, a live account, or a real user, write **NOT VERIFIED — REQUIRES HUMAN
   TESTING** and add it to `docs/human-queue.md`.

## The originality rule

Google's scaled-content-abuse policy is method-agnostic — human-written does not exempt
us. Volume-to-rank is the trigger, and affiliate sites were the hardest-hit category in
the March 2026 core update.

**No money page ships without at least one first-hand artifact** that could not have come
from a language model: an original screenshot, a real receipt, measured data, an
interactive tool, an original photo, or a quoted conversation with a real practitioner.
If the operator cannot supply one, the page does not get written.

The operator personally reads and approves every page before it publishes. This is not
optional and cannot be automated away.

## Compliance rules that are stricter than they look

- **FTC disclosure must be proximate to the link.** A footer link to an affiliate
  disclosure page does not satisfy this. Every money page carries a visible disclosure
  above the fold and adjacent to each CTA cluster.
- **All affiliate links** carry `rel="sponsored nofollow noopener"` and, where they open
  a new tab, `target="_blank"`.
- **Analytics requires consent.** GA4 must not fire before opt-in. Consent Mode v2,
  banner ships with the site, not after.
- **Verify each program's terms before shipping a redirect.** Some networks (Amazon among
  them) prohibit link cloaking or obscuring. Check, then build.

## Clinical practitioner rules

The operator is a registered dentist and oral surgeon of eleven years. That credential is
the project's core asset and its main liability, and it outranks any revenue consideration.

1. **Never place affiliate links in front of the operator's own patients.** Public
   education is one thing; monetising a treating relationship is categorically different.
2. **Disclose the financial interest prominently on every page.** The ADA Code of Ethics
   requires a dentist presenting educational or scientific information to disclose any
   monetary interest in products promoted — a duty that is arguably stricter than the FTC's
   and is owed independently of it.
3. **Prefer writing for professional peers over writing for patients.** The conflict of
   interest largely does not arise in B2B, and the commercial and ethical incentives point
   the same direction there.
4. **Never let commission rate influence a clinical opinion.** In consumer oral care the
   highest-paying products are disproportionately those of contested clinical value; where
   revenue and clinical honesty conflict, the product does not get promoted at all.
5. **A registration built over eleven years is worth more than this site will earn for
   years.** When a judgement call is close, that arithmetic decides it.

## Stack

| Layer | Choice | Why |
|---|---|---|
| Source of truth | GitHub | — |
| Hosting | Cloudflare Pages | Free tier + `_redirects` (real 302s), Workers, Turnstile. See `docs/decisions/0001`. |
| Domain | Custom, purchased | Program approval and brand. The one approved paid item. |
| Database / control | Google Sheets | Six tabs, not twenty-one. See `docs/00-brief.md`. |
| Automation | Google Apps Script | Form intake, notifications to the operator, scheduled reports. **Not** bulk email. |
| Email | Brevo free tier | Apps Script cannot do deliverability. See `docs/decisions/0002`. |
| Analytics | GA4 + Search Console | Consent-gated. |
| Click attribution | Edge redirect minting a subID | The only thing that joins a click to a payout. See `docs/decisions/0003`. |

## Cost rule

$25/year (domain) and $0/month recurring. Before proposing anything paid: find the free
option, state its limitation explicitly, and only recommend paying if the limitation
actually blocks the current phase. Record the reasoning in `docs/decisions/`.

## Engineering rules

- Semantic HTML, mobile-first, no framework, no build step unless one earns its place.
- Do not overengineer. If a Sheet solves it, use a Sheet. If static HTML solves it, use
  static HTML.
- The Apps Script web-app URL sits in client-side JS and is therefore **public**. A token
  in the same file is not a secret. Protect endpoints with Turnstile, a honeypot field,
  edge rate limiting, strict server-side validation, and append-only writes. Never return
  sheet contents from a public endpoint.
- No secrets in the repo. Use `.env.example` for shape, GitHub/Cloudflare secrets for values.
- Make incremental, logically grouped commits. Explain reasoning before architectural changes.

## Scope discipline

These are **deliberately not being built** in year one. Do not start them, and say so if
asked to:

- A content engine producing pages at volume
- An A/B testing framework — we will not have the traffic to resolve a test honestly,
  and calling a winner on a small sample is forbidden
- An automated research engine
- A social content engine posting across many platforms
- A multi-email drip funnel
- Multi-niche scaling
- Fifteen of the twenty-one originally specified spreadsheet tabs

Revisit only after phases 1–9 produce actual commissions.

## Working style

- Do the work rather than describing it. Research, decide, recommend with reasoning,
  build, test what can be tested, and report honestly on what could not be.
- Escalate only what genuinely requires the operator: account creation, payment, legal
  acceptance, OAuth authorization, page approval, publishing. Everything else, handle.
- Keep routine responses to a few lines. Reserve the long structured report format for
  phase gates.
- Log what only the operator can do in `docs/human-queue.md` as you discover it.
