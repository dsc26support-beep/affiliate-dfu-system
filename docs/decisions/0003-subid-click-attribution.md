# 0003 — Attribution via edge redirect minting per-click subIDs

**Date:** 2026-08-11 · **Status:** accepted

## Context

The original tracking plan specified UTM parameters, an Apps Script endpoint for click
logging, and CLICKS / CONVERSIONS / REVENUE tabs in Sheets.

## Problem

**No subIDs.** UTMs describe inbound traffic. They do not survive the hop to the merchant,
so they cannot connect a click to a commission. The mechanism that does is the network's
own tracking parameter — `subId`, `sid`, `u1`, `SubAffiliateID`, naming varies — passed on
the outbound link and read back off the commission report. Without it, conversion and
revenue rows are hand-typed numbers that cannot be attributed to a page, and every
conversion-rate conclusion drawn from them is unfounded.

**Client-side logging is lossy.** An Apps Script web app called from browser JS has
cold-start latency of a second or more and does not return usable CORS headers — the
standard workaround is a `no-cors` form-encoded POST whose response cannot be read, so
success and failure are indistinguishable. Ad blockers and page-unload races eat a further
meaningful share of outbound-click events.

**No network APIs.** Most affiliate networks give free accounts no API access. Commission
data arrives as a CSV download.

## Decision

```
GA4 (consent-gated)          → traffic and on-page events
Cloudflare Worker redirect   → mints a unique subID per click, logs it, 302s to merchant
Weekly CSV import            → commission rows pasted into REVENUE_IMPORT
Join on subID in Sheets      → click ↔ commission
```

Logging at the redirect edge rather than in the browser means nothing can block it.

**Attribution is weekly and manual, not real-time.** The dashboard must be built around
that honestly rather than implying revenue flows in automatically.

**Before shipping:** confirm each program's terms permit a redirect layer. Some prohibit
cloaking or link obscuring.

## What would reverse this

A chosen network offering free API access to commission data would replace the manual CSV
step, but not the subID scheme — that stays regardless.
