---
title: CareUnfold
slug: careunfold
status: In progress
summary: A local-first browser extension that shows the evidence behind doctor and clinic reviews in India, and is honest about what reviews cannot prove.
order: 6
placement: featured
presentation: evidence
preview: none
sourceUrl: https://github.com/suvodeep12/careunfold
related: []
---

Choosing a doctor in India often comes down to a star rating nobody can verify. CareUnfold sits beside a Maps listing and shows how much that rating depends on suspicious review patterns.

## What I built

- A strict suspicion filter for exact duplicate review text and same-day bursts from sparse accounts. It shows the original and filtered sample ratings side by side and keeps every excluded review and its reason visible.
- A sensitivity view comparing the original sample average with an exact-wording scenario.
- A verification-first policy: imported reviews start unverified, and the extension reports "insufficient evidence" rather than inventing a trusted rating.

## Engineering notes

All analysis runs locally in the browser extension. The filter applies equally to positive and negative reviews, and the interface says plainly that it is not a fraud detector or a measure of clinical quality. Installed builds were tested on real listings in Edge, with results and limits recorded in the repository.
