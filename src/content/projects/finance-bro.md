---
title: Finance Bro
slug: finance-bro
status: In progress
summary: A local-first personal finance app for India on Expo for Android, iOS and web, built by a two-person team. Automatic Android SMS import is the 2.0 goal.
order: 3
placement: featured
presentation: evidence
preview: none
sourceUrl: https://github.com/Starforge-lab/finance-bro
related: []
---

Finance Bro (a working name) is a mobile-first personal finance app for India, with English and INR as defaults. I build it with one other developer under the Starforge Lab organisation.

## What I worked on

- The local ledger schema with guarded persistence, and the manual-first v1 business layer behind Home, Budgets, Bills, Insights and Settings.
- A bank-alert parser that recognises verified HDFC UPI credit alerts, tells failure wording apart from UPI identifiers, and keeps unsafe or malformed amounts in review instead of saving them.
- CSV export on Android and web, and import handling that keeps identical pasted purchases separate.
- CI for Android release source builds, pinned Expo SDK baselines and checks that must pass before merge.

## Engineering notes

Every change lands through a reviewed pull request with conventional commits and CI gates. Parser behaviour is pinned by tests built from anonymised alert shapes. The 2.0 roadmap treats Android runtime behaviour, message privacy and correction safety as release gates, not afterthoughts.
