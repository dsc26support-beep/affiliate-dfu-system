# 0004 — Payout rail: Awin over SWIFT to ANZ Kiribati

**Date:** 2026-08-11 · **Status:** accepted, pending human verification

## Context

Operator is registered and resident in Kiribati, with no bank account outside the Pacific
and no realistic route to opening one. Since affiliate income cannot be received without a
working rail, this gates the entire project.

## What was ruled out

| Rail | Verdict | Evidence |
|---|---|---|
| **Payoneer** | **Unavailable.** Oceania support covers Australia, Fiji, NZ and PNG. Kiribati is not listed. | `VERIFIED` by absence — https://supportedcountries.com/payoneer/ |
| **Wise** | Restricted/unsupported for business use in Kiribati; Pacific coverage is Fiji mobile-money only. | `ESTIMATE` |
| **CJ Affiliate** | **Unusable.** CJ does not support direct bank transfers to local accounts outside the US, and Kiribati has no Payoneer fallback. $100 minimum. | `VERIFIED` |
| **PayPal** | Operates in Kiribati, but withdrawal requires a locally-issued Visa card or a US bank account. | `ESTIMATE` |

## What works

**ANZ Bank (Kiribati) accepts inbound international telegraphic transfers.** SWIFT
`BKIRKIKIXXX`. This is the rail everything else has to route through. `VERIFIED` —
https://www.anz.com/kiribati/en/personal/international-services/telegraphic-transfers/

Helpfully, Kiribati's currency is the Australian dollar, so settlement is in a major
currency rather than an exotic one.

**Awin is the network built for this.** It processes international transfers via Payoneer
Global Bank Transfer *or* **international wire over SWIFT** — the latter specifically for
payments to banks outside the currency region, which is exactly this case. It also offers
direct Wise integration across 50+ currencies and local transfers in 30+ countries, and is
documented as materially better than CJ for publishers outside major markets. `VERIFIED` —
https://success.awin.com/s/article/what-are-the-available-payment-methods

Convenient convergence: Awin owns ShareASale, where the verified $30/month lifetime
recurring Thalamus programme sits.

**Amazon Associates is technically possible but economically poor.** Cheques post
internationally, but the threshold is $100 **and Amazon deducts a $15 processing fee from
every cheque** — a 15% haircut before ANZ's own inward-clearing fees, on an instrument that
takes weeks to clear in Kiribati. `VERIFIED` — Associates Central. Direct deposit needs a
US, UK or Eurozone account, which is unavailable.

## Decision

1. **Primary: Awin**, paid by international SWIFT wire to ANZ Kiribati.
2. **Secondary: direct merchant partnerships** that pay by wire — negotiated individually,
   and the most likely route for any loupe-manufacturer arrangement (see H-014).
3. **Deprioritise Amazon Associates.** The $15 cheque fee plus the three-qualifying-sales-
   in-180-days clause makes it a poor first application. Revisit only at volume.
4. **Do not pursue CJ.**

## The fee trap, which changes the targets

Inward telegraphic transfer fees at ANZ plus intermediary SWIFT deductions typically run
AUD 10–30 per transfer. `ESTIMATE` — needs confirming with ANZ Kiribati directly.

Against a $50 network threshold that is a haircut of up to 50%. **Set payout thresholds as
high as each network permits — $200 or more — and withdraw infrequently.** Frequent small
withdrawals would donate a large share of early revenue to intermediary banks.

This also breaks a milestone in `docs/00-brief.md`. "First commission of any size by month
6" was chosen to prove the click → subID → payout chain end to end, but a small commission
cannot be withdrawn here. The milestone is therefore split: **first commission *recorded in
the network dashboard*** proves attribution and is the real month-6 test; first commission
*received in the bank* is a later, larger milestone.

## What would reverse this

Any route to an Australian or NZ account — Kiribati uses AUD and ANZ operates in both
markets, so if the operator's circumstances change this is the first thing to revisit. It
would restore Payoneer, Amazon direct deposit, and effectively every network.

## Not verified

**NOT VERIFIED — REQUIRES HUMAN TESTING.** No source confirms Awin accepts Kiribati-resident
applicants; Awin does not publish a country list, and eligibility surfaces only at signup.
The operator must attempt registration. Until then this decision is provisional, and no
site code should begin.
