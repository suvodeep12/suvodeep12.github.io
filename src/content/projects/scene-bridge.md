---
title: Scene Bridge
slug: scene-bridge
status: In progress
summary: Local-first movie and TV discovery with pairwise picks, TV Time import and explainable recommendations from an event-sourced taste profile.
order: 5
placement: featured
presentation: evidence
preview: none
sourceUrl: https://github.com/suvodeep12/recommender
related: []
---

Streaming recommendations serve the platform's catalogue, and you can't see or correct what they learned. Scene Bridge keeps the whole taste profile in one local SQLite file and treats every recommendation as a hypothesis until you react to it.

## What I built

- A FastAPI backend with a dependency-free HTML, CSS and JavaScript client.
- Seeding from TMDB search or a TV Time export, with a match review before anything is saved.
- Adaptive this-or-that comparisons, where both the winner and the loser train the profile.
- Recommendations that list the genres, people and keywords behind them, plus free-text taste notes that steer the profile.

## Engineering notes

Every explicit action is an immutable event; the taste profile is derived and can be rebuilt from the journal. Event weights decay over a year, with floors for strong signals. Ranking uses scikit-learn TF-IDF features and cosine similarity. The offline test suite uses fake TMDB responses, so it needs no network or token.
