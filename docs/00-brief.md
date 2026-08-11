# Project brief

The answers here drive every downstream decision. Sections marked **[OPERATOR]** can only
be filled in by the human — they are not researchable.

Last updated: 2026-08-11 (§3 answered; niche recommended in `docs/01-research.md`)

---

## 1. Constraints (settled)

| Constraint | Value |
|---|---|
| Budget | ~$25/year (domain). $0/month recurring software. |
| Time available | Under 5 hours/week (~20 hrs/month) |
| Buyer geography | Audience US/global dentists. Operator in **Kiribati**, no offshore account — see `decisions/0004` |
| Realistic output | 1–2 original money pages per month |

## 2. Where the hours go

| Recurring task | Hours/month |
|---|---|
| Reviewing + approving pages before publish | 2–4 |
| Producing the first-hand artifact for new pages | 4–8 |
| One traffic channel, low cadence | 3–5 |
| Weekly revenue CSV import + reading the dashboard | 1 |
| Program applications / correspondence (front-loaded) | 2–4 |

## 3. Unfair advantage — **ANSWERED 2026-08-11**

- **Dentistry and oral surgery — 11 years in practice.** The dominant asset. A licensed
  clinical credential is close to unique in affiliate marketing and is precisely the
  first-hand experience Google's quality guidance rewards in health-adjacent content.
- **Translation** — religious, IT security, and medical text. The medical strand compounds
  with the clinical background.
- **Web development pre-AI, plus an app built with Claude Code.** Removes implementation
  from the critical path. Not monetisable on its own — that market is saturated — but it
  means the binding constraint is clinical writing time, not build capacity.
- **Fast learner.**
- **Geopolitics** — people regularly ask for the operator's read. Genuine credibility, but
  near-zero commercial intent. Scored and rejected in `docs/01-research.md`.

**Consequence.** The first-hand artifact required by `CLAUDE.md` is nearly free inside
dentistry (equipment already owned, clinical opinion already formed) and expensive
everywhere else. At 20 hrs/month that difference decides viability.

**Constraint discovered alongside it.** Professional-conduct rules — ADA Code of Ethics
disclosure duties, state/national dental board advertising rules, FTC — materially limit
what a practising clinician may monetise. See `docs/01-research.md`. This pushes the
project toward writing for professional peers rather than for patients.

## 4. Traffic strategy

- **Primary: SEO.** Chosen *because of* the low time budget, not despite it — content
  compounds without weekly attention, whereas short-form video decays the moment posting
  stops. Viable only if the niche is narrow enough that national brands are not competing
  for the terms, and every page carries first-hand originality.
- **Secondary: one low-cadence channel.** Either Pinterest (long pin half-life, tolerates
  batch scheduling) or genuine participation in one community where the operator is
  already credible — the latter doubles as customer research.
- **Not doing:** multi-platform social posting, paid traffic, outreach link building.

## 5. Targets and kill criteria

- **Month 6** — site live on own domain, ≥2 programs approved, 6+ original pages, ≥300
  monthly visits, **≥1 commission recorded in a network dashboard**.

  Note the wording change. The original milestone was "first commission of any size
  *received*", but per `decisions/0004` a small commission cannot be withdrawn from
  Kiribati — thresholds are $50–100 and inward wire fees run AUD 10–30. So the month-6 test
  is that a commission *appears and is attributable to a page via subID*, which is what
  actually proves the chain. Money reaching the bank is a later, larger milestone.
- **Month 12** — ≥2,000 monthly visits, ≥$100/month.
- **Kill/pivot gate at month 9** — under 500 monthly organic visits and zero commissions
  means the niche or the channel is wrong. Change one of them. Do not add features to
  compensate.

Reference arithmetic: at 4% affiliate CTR × 3% merchant conversion × $40 commission,
$500/month requires roughly 10,000 monthly visitors. `ESTIMATE` — rates vary widely by
niche. The point of writing it down is that it correctly reframes the project as a
traffic problem rather than a build problem.

## 6. Google Sheets tabs (six, not twenty-one)

`CONFIG` · `OFFERS` · `PAGES` · `CLICKS` · `LEADS` · `REVENUE_IMPORT`

Every row carries a stable unique ID. Row numbers are never used as identifiers. Add
further tabs only when something concrete needs them.

## 7. Phase sequence

| Phase | Work | Gate | Target |
|---|---|---|---|
| 0 | This brief + repo scaffolding | Brief §3 answered | Week 1 |
| 1 | 6 niches × 7 sourced dimensions | Operator picks one | Weeks 1–2 |
| 2 | Approval path per program | ≥2 programs attainable | Week 3 |
| 3 | Domain + Cloudflare Pages + legal + consent + GA4 + Search Console | Site live | Week 4 |
| 4 | 3 pages only: pillar guide, review w/ artifact, comparison | Operator approves each | Weeks 5–8 |
| 5 | Apply to programs | Approved (a wait — spend it on phase 6) | Week 9 |
| 6 | SEO foundation + one secondary channel | First 100 real visitors | Weeks 9–16 |
| 7 | Edge redirect w/ subIDs + weekly CSV import + dashboard | One click traced to one commission | Weeks 17–20 |
| 8 | Email capture only — no sequence yet | Capture + unsubscribe work | Week 21 |
| 9 | Monthly growth loop | — | Ongoing |
