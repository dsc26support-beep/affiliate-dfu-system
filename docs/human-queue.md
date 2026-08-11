# Human action queue

Things only the operator can do. Agents add to this list as they discover blockers; they
never mark an item done on the operator's behalf.

Status: `BLOCKING` (work is stopped) · `SOON` (needed next phase) · `LATER` · `DONE`

---

## BLOCKING

### H-012 — Confirm licensing jurisdiction and check its advertising rules
**Blocks:** Phase 2
**Effort:** ~45 minutes
Which dental board or council holds your registration? It determines which advertising and
endorsement rules apply, and they vary considerably. Also confirm whether that regulator
permits a registered dentist to run affiliate content at all, and under what disclosure
terms. This is the one item where getting it wrong costs more than the site earns — an
eleven-year registration is worth categorically more than the affiliate income.

Secondary: your own country of residence affects affiliate network eligibility and payout
method, separately from where your audience is.

---

## SOON

### H-002 — Decide buyer geography
**Blocks:** nothing yet; changes program availability and commission rates in Phase 2
**Effort:** 5 minutes
Default if unanswered: build US-primary with EU-compliant consent handling from day one.

### H-003 — Buy the domain
**Blocks:** Phase 3
**Effort:** ~30 minutes · **Cost:** ~$12/year
Wait until the niche is chosen in Phase 1 so the name fits. Cloudflare Registrar sells at
cost with no first-year markup and no renewal jump, and keeps DNS in the same place as
hosting.

### H-004 — Create the Cloudflare account and connect the GitHub repo
**Blocks:** Phase 3
**Effort:** ~30 minutes
Free tier. Cloudflare Pages deploys on git push from this repository.

### H-005 — Create GA4 property and verify Google Search Console
**Blocks:** Phase 3 completion
**Effort:** ~30 minutes
Search Console verification requires DNS or file access, so it follows H-003.

### H-006 — Authorize Apps Script OAuth scopes
**Blocks:** Phase 3 form intake
**Effort:** ~10 minutes
Consider whether to use a dedicated Google account rather than the primary personal one —
the Sheets become the entire database, and account-level problems would take the business
down with them.

---

## LATER

### H-007 — Read and approve every page before publish
**Recurring, every page.** ~30–60 min each. Non-negotiable — this is the main defence
against the scaled-content-abuse pattern that hit affiliate sites hardest in March 2026.

### H-008 — Produce the first-hand artifact for each money page
**Recurring, every money page.** 2–4 hrs each. Screenshot, receipt, measured data,
original photo, or a real practitioner conversation. No artifact, no page.

### H-009 — Apply to affiliate programs, accept terms
**Phase 5.** ~1–2 hrs per program. Legal acceptance cannot be delegated. Note Amazon's
three-qualifying-sales-in-180-days clause — apply only once there is traffic.

### H-010 — Weekly commission CSV import
**Recurring, ~15 min/week from Phase 7.** Most networks give free accounts no API;
commission data arrives as a manual download.

### H-011 — Rename the repository
**Effort:** 5 minutes
"DFU" in `affiliate-dfu-system` is opaque. Worth changing before the repo accumulates
history and inbound links. Best done once the niche is chosen.

---

## DONE

### H-001 — Answer the unfair-advantage section of the brief ✅ 2026-08-11
Answered. Recorded in `docs/00-brief.md` §3; drove `docs/01-research.md`.
