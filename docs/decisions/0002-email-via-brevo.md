# 0002 — Email through Brevo's free tier, not Google Apps Script

**Date:** 2026-08-11 · **Status:** accepted

## Context

The original plan specified a ten-email drip sequence sent via Apps Script and Gmail.

## Problem

**Quotas.** A free consumer Google account gets 100 email *recipients* per day and 90
minutes of total trigger runtime per day. At ten emails per subscriber that caps the
funnel at roughly ten new subscribers per day. `VERIFIED` —
https://developers.google.com/apps-script/guides/services/quotas

**Deliverability, which is worse.** Since Google's and Yahoo's 2024 bulk-sender rules,
promotional mail requires SPF/DKIM/DMARC alignment, one-click list-unsubscribe, and a
spam complaint rate under 0.3%. Marketing mail sent from a personal Gmail address via
`MailApp` satisfies none of these. The realistic failure mode is the Google account being
flagged — the same account holding the Sheets that are the entire database.

## Decision

Email moves to Brevo's free tier: unlimited contacts, 300 emails/day, automations
included. MailerLite was the alternative but its free plan dropped to 250 subscribers and
2,500 emails/month in July 2026. `VERIFIED` —
https://www.mailerlite.com/help/free-plan-update-faq

Apps Script keeps what it is genuinely good at: form intake, transactional notifications
to the operator, data cleanup, scheduled reports.

Note that per the phase plan, only email *capture* ships in Phase 8. The sequence itself
is deferred until there is a list worth mailing.

## What would reverse this

Moving to Google Workspace (raises limits to 1,500 recipients/day and 6 hours of trigger
runtime) would fix the quota problem but not the deliverability problem, so it is not
sufficient on its own.
