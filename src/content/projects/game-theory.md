---
title: Who Inherits the World?
slug: game-theory
status: Shipped
summary: A living prisoner's dilemma in the browser. Six strategies evolve on a 48×48 grid while you paint in defectors, add mistakes and rewind history.
order: 4
placement: featured
presentation: playable
preview: live
liveUrl: https://suvodeep12.github.io/game-theory/
sourceUrl: https://github.com/suvodeep12/game-theory
related: []
---

Every generation, each creature plays its eight neighbours and copies whoever nearby scored best. Cooperation spreads, collapses and recovers in front of you.

## What I built

- A seeded encounter engine for six strategies, covering payoffs, encounter lengths and mistakes.
- The evolution grid, preset scenarios and a timeline you can rewind and rewrite.
- A canvas world with a palette for painting in defectors or storms of mistakes, plus an inspector.
- A 39-second film, "One bad apple", rendered from the simulation.

## Engineering notes

Everything runs in the visitor's browser: no backend, keys, accounts or database. The engine and grid logic have their own tests, separate from the canvas interface.
