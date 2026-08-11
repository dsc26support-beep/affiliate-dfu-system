# 0001 — Host on Cloudflare Pages with a custom domain

**Date:** 2026-08-11 · **Status:** accepted

## Context

The original plan specified GitHub Pages on a `username.github.io/repo` URL, under a
strict zero-cost rule.

## Problem

Three things break:

1. **Program approval.** A subdirectory on a shared domain reads as a hobby project to
   affiliate program reviewers. Amazon Associates requires a live site with real content
   and a published privacy policy; networks like Impact, ShareASale and CJ routinely
   reject applicants with no custom domain or thin sites. `VERIFIED` —
   https://affiliate-program.amazon.com/help/operating/agreement
2. **No server-side redirects.** GitHub Pages serves static files only. A centralised
   affiliate redirect layer would have to be a meta-refresh or JS hop: slower, leaks
   referrer inconsistently, and edges toward cloaking behaviour that several networks
   including Amazon prohibit.
3. **No edge logic.** No rate limiting or bot filtering in front of public form endpoints.

## Decision

Buy a custom domain (~$12/year) and deploy to Cloudflare Pages. GitHub remains the source
of truth; only the deploy target changes.

Cloudflare Pages' free tier adds, at no cost: a `_redirects` file for real 302s, Workers
for edge tracking endpoints, Turnstile for form spam protection, and analytics that ad
blockers intercept less often than GA4.

## Cost

$12/year, against a stated budget of $25/year and $0/month recurring. This is the single
highest-return exception to the zero-cost rule in the project.

## What would reverse this

Evidence that the chosen niche's affiliate programs approve subdomain-hosted sites, and a
decision not to run a redirect layer at all. Reversal gets harder once the domain has
accumulated authority and inbound links — decide early.
