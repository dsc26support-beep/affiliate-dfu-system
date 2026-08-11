# Phase 2 — Approval path

Date: 2026-08-11 · Niche: #1, clinical equipment & ergonomics for practising dentists
Jurisdiction: **Kiribati**, no offshore bank account (answered 2026-08-11)

## Verdict

**Gate 1 (payout): CONDITIONALLY CLEARED — one narrow rail found. See `decisions/0004`.**
**Gate 2 (regulator): PARTIALLY CLEARED — no prohibition found, but rules are thin.**
**Gate 3 (programs): FAILS AS ORIGINALLY CONCEIVED — passes in modified form.**

The niche survives, but not in the shape Phase 1 assumed. The equipment thesis was
half wrong and the correction is below. Read gate 3 first — it changes the strategy.

---

## Gate 3 — Programs. The finding that changes the plan

**No affiliate programme could be found for any major loupe manufacturer.** LumaDent,
Ultralight Optics, SurgiTel and Orascoptic were each searched directly and through
programme directories. They sell direct, and several run trade-in and upgrade offers
instead of affiliate schemes.

This was flagged in Phase 1 as the single largest unknown, and it resolved against us.
Stating it plainly rather than burying it: **the most attractive content wedge in this
niche has no direct affiliate monetisation.**

`VERIFIED` by absence — searched 2026-08-11 across manufacturer sites and directories.
Absence of evidence is weaker than evidence of absence, so H-014 asks the operator to
email two manufacturers directly. Direct B2B partnerships are often unpublished.

### What does have programmes

| Programme | Terms | Source status |
|---|---|---|
| Thalamus (patient-education software for practices) | **$30/month flat, lifetime recurring**, via ShareASale | `VERIFIED` |
| Dental lab B2B referral (e.g. China Dental Design) | **8–12% lifetime recurring** on referred clinic invoices | `VERIFIED` |
| Dentistry Support, Dentulu professional, Uniqa Dental Partners | Exist; terms unread | `ASSUMPTION` |
| Amazon Associates | Low single digits on health; covers lights, batteries, loupe care, ergonomic seating | `VERIFIED` |

Recurring B2B software commissions are worth more per referral than any one-off equipment
sale would have been. A $30/month lifetime referral is worth $360/year and compounds; a 5%
commission on a $1,200 loupe is $60 once. **The failure of the equipment thesis may be a
better outcome than its success would have been.**

### The corrected strategy

Separate the traffic layer from the money layer — they do not have to be the same pages.

- **Traffic and authority layer: ergonomics and magnification.** This is where the
  operator's eleven years are irreplaceable and where the originality artifact is free.
- **Money layer: B2B software and services with recurring commissions**, plus Amazon for
  the accessories and seating that ergonomics content naturally recommends.

The evidence base for the traffic layer is unusually strong, and it is peer-reviewed
rather than vendor-sourced:

- Musculoskeletal pain prevalence among dental professionals: **64–93%** across systematic
  reviews. Neck 65.25%, lower back 63.5%, shoulder 46.25%. `VERIFIED` — systematic review,
  https://pubmed.ncbi.nlm.nih.gov/36278379/
- Loupe use is significantly associated with reduced discomfort in lower back, neck,
  shoulders, elbows, upper back and feet. `VERIFIED` —
  https://onlinelibrary.wiley.com/doi/10.1155/2020/8828709
- **Only 12.25% of dentists were using loupes at the time of study, despite 66% having
  tried them.** `VERIFIED` — same source.

That last figure is the content thesis in one number: a near-universal occupational
problem, an intervention with evidence behind it, and 12% adoption. The gap between 66%
who tried and 12% who persisted is a question no vendor guide will answer honestly,
because the answer is usually that the loupes were specified or fitted wrong. An operator
of eleven years can answer it.

---

## Gate 1 — Payout. Resolved, narrowly

Operator is in **Kiribati with no offshore account** — the hardest of the cases considered.
Full analysis and sources in [`decisions/0004`](decisions/0004-payout-rail-kiribati.md).

**Ruled out:** Payoneer (Oceania support covers AU, Fiji, NZ, PNG — not Kiribati), Wise
(restricted), CJ Affiliate (no bank transfers outside the US, and no Payoneer fallback
here), PayPal (withdrawal needs a local Visa card or US account).

**The rail that works:** ANZ Bank (Kiribati) accepts inbound international telegraphic
transfers, SWIFT `BKIRKIKIXXX`. Kiribati's currency is AUD, so settlement is in a major
currency. `VERIFIED`.

**The network that fits it:** **Awin**, which routes international payments over SWIFT
specifically for banks outside the currency region, and is documented as materially better
than CJ for publishers outside major markets. Awin also owns ShareASale, where the verified
Thalamus $30/month lifetime recurring programme sits. `VERIFIED`.

**Amazon deprioritised.** Cheques post internationally but carry a **$15 fee per cheque**
on a $100 threshold, before ANZ clearing costs, on an instrument taking weeks to clear.
Combined with the three-sales-in-180-days clause, it is a poor first application.

**The fee trap.** Inward telegraphic transfer plus intermediary SWIFT deductions run an
estimated AUD 10–30 per transfer. Against a $50 threshold that is up to a 50% haircut.
**Set thresholds as high as each network allows and withdraw infrequently.**

**Still conditional.** Awin publishes no country list and eligibility appears only at
signup, so this is **NOT VERIFIED — REQUIRES HUMAN TESTING** (H-015). It is the one thing
that must be tested before any page is written.

Also `VERIFIED` and actionable: ShareASale requires a business email on the site's own
domain and rejects Gmail. Raises the priority of H-003.

## Gate 2 — Regulator

The Fiji Dental Council publishes a Dental Practitioner Code of Conduct (2016), Scope of
Practice Guidelines, and Guidelines for Conducting Private Dental Practice. **No specific
prohibition on affiliate or endorsement content was located**, and no Kiribati-specific
dental advertising code was found at all. `VERIFIED` that the documents exist —
https://fijimds.com/fiji-dental-council/dental-professional-standards/ ; `NOT VERIFIED`
as to their contents, which were not retrievable in full.

**Silence is not permission.** Per the standing rule in `CLAUDE.md`, where a Pacific
council is silent the project defaults to the stricter ADA standard: prominent disclosure
of monetary interest on every page, no affiliate links in front of the operator's own
patients, and no commission-influenced clinical opinion. Writing for professional peers
rather than patients keeps us well inside any plausible reading of these codes.

Outstanding: whether the operator also holds registration in a second jurisdiction, which
would import that regulator's stricter rules. Added as H-013.

---

## Gate condition

Two viable programmes that accept the operator, pay through an available rail, and clear
the regulator.

**Currently: 1.5 of 2, pending one signup test.** Thalamus (ShareASale/Awin) and the
dental-lab B2B programme both have verified recurring terms, and Kiribati is not on
ShareASale's block list. The payout rail now has an identified route (Awin over SWIFT to
ANZ Kiribati) but it is unconfirmed for a Kiribati resident.

The gate clears the moment H-015 succeeds. If Awin rejects Kiribati, the fallback is direct
merchant partnerships paying by wire, which do not depend on any network's country policy —
and which H-014 already tests.

The fallback (#3, bruxism/TMJ) is not triggered. Gate 3 failed on the equipment thesis,
not on the niche, and the corrected strategy is stronger than the original.

## Not verified

- Whether loupe manufacturers run unpublished direct partnerships → H-014
- Full contents of the Fiji Dental Council code → H-013
- Whether Awin accepts Kiribati-resident applicants → H-015, decides the phase
- Actual ANZ Kiribati inward transfer fees → H-015
- Whether Thalamus and the lab programme accept Pacific applicants → requires application
- Every payout claim above is `ESTIMATE` until the operator attempts account creation.
  **NOT VERIFIED — REQUIRES HUMAN TESTING.**

## Next

Phase 3 is blocked on **H-015**: attempt an Awin registration and confirm Kiribati is
selectable. That single test decides whether the network route works or whether the project
runs entirely on direct merchant partnerships.
