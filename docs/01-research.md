# Phase 1 — Niche research

Date: 2026-08-11 · Input: `docs/00-brief.md` §3

## The finding that reframes the project

Eleven years practicing dentistry and oral surgery is not one input among several. It is
a **licensed clinical credential**, and it is close to unique in affiliate marketing.

This matters more in 2026 than it would have three years ago. Affiliate sites were the
hardest-hit category in the March 2026 core update, and the pattern being demoted is
content assembled by people with no first-hand access to the subject. A registered
clinician writing from eleven years of operative experience is the *opposite* of that
pattern — and it is the profile Google's own quality guidance describes as ideal for
health-adjacent content.

The web-development background matters too, but differently: it removes the build from
the critical path. It is not a monetisable advantage on its own — that market is
saturated — but it means the constraint on this project is purely the operator's clinical
writing time, not implementation.

---

## Scoring

Six niches, seven dimensions, scored 0–10, with the operator-advantage dimension weighted
double and a risk subtraction per the original §7 formula. Maximum 80.

| # | Niche | Demand | Comm. intent | Prog. avail | Economics | Competition (inv.) | Pain evidence | **Advantage ×2** | Risk | **Total** |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **Clinical equipment & ergonomics for practising dentists (B2B)** | 4 | 9 | 5 | 8 | 8 | 8 | **20** | −2 | **60** |
| 2 | Consumer oral care / patient product education (B2C) | 10 | 8 | 9 | 5 | 2 | 8 | **18** | −8 | **52** |
| 3 | Bruxism / night guards / TMJ (narrow B2C) | 7 | 9 | 6 | 7 | 5 | 10 | **20** | −5 | **59** |
| 4 | New-graduate & dental-student practice setup | 4 | 8 | 5 | 6 | 7 | 8 | **18** | −2 | **54** |
| 5 | Cybersecurity / privacy tools | 10 | 10 | 10 | 9 | 1 | 7 | **6** | −6 | **47** |
| 6 | Geopolitics commentary | 9 | 1 | 2 | 2 | 3 | 3 | **14** | −5 | **29** |

### Sourcing status of these scores

Per `CLAUDE.md`, every score is labelled. Being blunt about this because the numbers look
more precise than they are:

- **Commercial intent, competition, pain evidence** — `ESTIMATE`, from reading live SERPs
  and the vendor landscape. Directionally reliable.
- **Program availability, economics** — `VERIFIED` for niches 2 and 5, where public
  commission pages exist (see below). **`ASSUMPTION` for niche 1** — this is the single
  biggest unknown in the table and the thing Phase 2 exists to resolve.
- **Search demand** — `ESTIMATE` only. No Keyword Planner access yet; these are relative
  rankings from SERP behaviour, not volumes. Do not treat them as data.
- **Operator advantage** — the only dimension scored with confidence, because it comes
  from the operator directly.

Verified commission data found: consumer oral care programs pay 15–30% (MySmile 15–30%,
HiSmile 15%, Burst up to 20%), with 30-day cookies typical. B2B dental lab referral
programs advertise 8–12% *lifetime recurring*. Dental practice-management software is a
$3.1B market (2025) growing toward $8.2B by 2035.

---

## Deep dives — top 3

### #1 · Clinical equipment & ergonomics for practising dentists — **60**

**Who buys.** Practising dentists and hygienists, buying loupes ($500–2,500), lights,
seating, and practice software. Purchases are researched for weeks and made once every
several years.

**The gap.** Search the existing loupe buying guides and nearly all of them are published
by companies that sell loupes. That is a genuine, checkable trust vacuum: there is no
widely-cited independent guide written by someone who has actually operated in loupes for
eleven years. Vendor guides cannot say "this magnification is wrong for most people" or
"this brand's fit process is the reason you have neck pain."

**Why it fits the constraints.** Musculoskeletal injury is one of the most-documented
occupational problems in dentistry, and it is exactly what magnification and ergonomics
address — so the commercially valuable content and the genuinely useful content are the
same content. The first-hand artifact is close to free: the operator already owns the
equipment, can photograph their own setup, and has eleven years of opinion about what
failed. That is the difference between a 1-hour page and a 4-hour page, which at 20
hrs/month is the difference between viable and not.

**Why it is not YMYL in the damaging sense.** This is professional equipment written for
professional peers, not health advice written for patients. It sidesteps both Google's
heaviest scrutiny and — more importantly — the ethical problem below.

**The risk, stated plainly.** Affiliate program availability is unverified. Several loupe
manufacturers sell direct with no affiliate program at all. If Phase 2 finds fewer than
two viable programs, this niche fails its gate and we go to #3. This is the one thing that
could sink the recommendation.

### #3 · Bruxism / night guards / TMJ — **59**

Effectively tied with #1, and the strongest consumer-facing option. Pain evidence scores
10 because the search population is in genuine discomfort and searching with high intent,
and the operator can speak to it with real authority. Economics are decent ($100–400 AOV).

It scores lower than #1 only on risk: it is patient-facing, which re-introduces both YMYL
scrutiny and the professional-conduct problem. **Worth holding as the fallback** if #1
fails its Phase 2 gate, and worth considering as a second content cluster later.

### #2 · Consumer oral care — **52**, and a warning

This looks like the obvious choice and it is the trap. Three reasons:

1. **Competition.** Wirecutter, Healthline, and manufacturer sites own these SERPs, and
   "best electric toothbrush" is precisely the query class AI Overviews have hollowed out.
2. **Economics are worse than they look.** Amazon's health and personal care rate is low
   single digits. The 15–30% programs are DTC whitening brands.
3. **That last point is the real problem** — see below.

---

## The professional-conduct problem, which is not hypothetical

This deserves its own section because it is the highest-consequence finding in this phase.

The ADA Code of Ethics requires a dentist presenting educational or scientific information
to **disclose any monetary or other special interest** in products promoted. State dental
boards regulate advertising independently, and the FTC layers on top. The principle stated
most sharply in the guidance reviewed: **paying for a referral is always a conflict of
interest.**

The sharp edge is this: **in consumer oral care, the highest-commission products are
disproportionately the ones a practising clinician should be most reluctant to endorse.**
DTC whitening kits pay 15–30% precisely because the margins are large and the clinical
value is contested. Your own operating rules (`CLAUDE.md`) forbid promoting an inferior
product because it pays more. In this niche that rule and the revenue model point in
opposite directions, permanently.

Three practical boundaries, which are now recorded in `CLAUDE.md` scope:

1. **Never place affiliate links in front of your own patients.** Public education content
   is one thing; monetising the treating relationship is a different thing entirely.
2. **Disclose the financial interest prominently**, not just in a footer — this is both an
   FTC requirement and an ADA veracity requirement, and the ADA framing is arguably stricter.
3. **Check your own regulator's rules**, which depend on where you are licensed. See the
   open question below.

The underlying economics: a dental registration built over eleven years is worth
categorically more than any affiliate income this site will produce for years. That is not
a reason to avoid the project — it is the reason to build it on the B2B side, where the
conflict largely does not arise.

---

## Why 5 and 6 lose

**Cybersecurity (47).** Best raw economics on the board — high commissions, abundant
programs, huge intent. It fails on advantage: translating IT-security text is not the same
as practising security, and this is among the most saturated affiliate niches in existence.
Entering it without a genuine practitioner edge at under 5 hrs/week is not viable.

**Geopolitics (29).** Genuine interest and evidently real credibility with people who ask,
but commercial intent is close to zero and there is almost nothing to affiliate. It could
make a good newsletter. It will not make an affiliate business, and it should not be
allowed to consume the 20 hrs/month.

---

## Recommendation

**Niche #1 — clinical equipment and ergonomics for practising dentists**, with #3
(bruxism/TMJ) held as the fallback if Phase 2 cannot find two viable programs.

The reasoning in one line: it is the only option where the operator's rarest asset, the
lowest competition, the cheapest first-hand originality, and the smallest ethical exposure
all coincide.

Its weakness is real and singular — unverified program availability — and Phase 2 is
designed to test exactly that before any page is written.

---

## Not verified in this phase

- **Search volumes.** No Keyword Planner access. All demand scores are relative estimates.
- **Affiliate program availability for niche #1.** The central unknown. Phase 2's gate.
- **Competitor revenue or traffic.** Not observable with free tools; not estimated.
- **Whether the operator's regulator permits this at all.** Jurisdiction-dependent — see
  the open question in `docs/human-queue.md`.

## Next

Phase 2 (`prompts/phase-2-approval-path.md`) — but it needs the licensing jurisdiction
first, since that determines which dental board's advertising rules apply.
