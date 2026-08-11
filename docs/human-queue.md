# Human action queue

Things only the operator can do. Agents add to this list as they discover blockers; they
never mark an item done on the operator's behalf.

Status: `BLOCKING` (work is stopped) · `SOON` (needed next phase) · `LATER` · `DONE`

---

## BLOCKING

### H-013 — Confirm country, regulator, and above all your banking access
**Blocks:** Phase 3 (everything)
**Effort:** ~30 minutes

Three questions, in order of how much they matter:

1. **Do you hold, or can you open, a bank account outside the Pacific** — Australian, NZ,
   US or UK? This is the decisive one. Such an account collapses the entire payout problem
   and makes every programme reachable. Without one, and if you are in Kiribati rather than
   Fiji, no confirmed rail was found and the business model may not be workable as designed.
2. **Which country holds your registration**, exactly? Payoneer supports Fiji; Kiribati was
   not found in its supported list. ShareASale blocks Vanuatu but not Fiji, Kiribati or PNG.
3. **Do you hold registration in a second jurisdiction?** A UK, Australian or NZ
   registration would import that regulator's stricter advertising rules regardless of
   where you practise.

### H-014 — Email two loupe manufacturers about direct partnership
**Blocks:** nothing, but materially improves the monetisation picture
**Effort:** ~20 minutes

No published affiliate programme was found for LumaDent, Ultralight Optics, SurgiTel or
Orascoptic. Direct B2B arrangements are frequently unpublished and are often granted to
credentialled clinicians precisely because the endorsement is worth more. Worth two emails
introducing yourself as a practising oral surgeon of eleven years planning independent
comparison content. A "no" costs nothing; a "yes" changes the economics of the niche.

---

## SOON

### H-002 — Decide buyer geography
**Blocks:** nothing yet; changes program availability and commission rates in Phase 2
**Effort:** 5 minutes
Default if unanswered: build US-primary with EU-compliant consent handling from day one.

### H-003 — Buy the domain **and set up an email address on it**
**Blocks:** Phase 3, and ShareASale registration specifically
**Effort:** ~30 minutes · **Cost:** ~$12/year
Niche is now chosen, so the name can be picked. Cloudflare Registrar sells at cost with no
first-year markup and no renewal jump, and keeps DNS alongside hosting.

Upgraded from SOON: ShareASale requires a business email on your own domain and will not
accept a Gmail address (`VERIFIED`). Cloudflare Email Routing forwards a domain address to
your existing inbox for free, so this adds no cost.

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

### H-012 — Confirm licensing jurisdiction ✅ 2026-08-11
Answered: Pacific region. Superseded by H-013, which narrows to the specific country and
the banking question that actually governs viability.
