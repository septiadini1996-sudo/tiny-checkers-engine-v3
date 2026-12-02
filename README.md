# Tiny Checkers Engine v3

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/septiadini1996-sudo/tiny-checkers-engine-v3/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/septiadini1996-sudo/tiny-checkers-engine-v3/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A self-contained English draughts engine in a single `main.py`
(3,497 bytes as committed, lzma packed by the kit's compress; Python 3.13 stdlib only).
It speaks the contest environment protocol (`POST /game`, `/move`,
`/resign` at `MAKEFUN_ENV_URL`) and is fully deterministic: a fixed node
budget, no wall clock, no randomness, so scored games replay byte-for-byte.

## Why v3

v2 played at v1's level locally but scored Elo 947 against v1's 1264:
its node budget made its total think about 2.3x v1's, v1 already used
199 s of the trial's 360 s clock, so v2's clock died mid-trial and the
remaining games were automatic time losses. v3 keeps v2's engine
unchanged and fixes only the budget: **6,500 + (24 − pieces) × 400
nodes per move**, endgame growth flattened because endgames hold the
most moves. Projected trial think is ~182 s of the 360 s clock.

## Design

- **Bitboard move generation** over the 32 dark squares, with recursive
  multi-jump enumeration (compulsory captures, crowning ends the move,
  jumped pieces removed immediately — the contest's OpenSpiel dialect).
- **Search:** iterative-deepening negamax with PVS, a transposition table
  (mate-adjusted scores, exact quiet-ply count in the key), killer moves
  and history ordering, late-move reductions for quiet moves, and capture
  quiescence. The 40-quiet-ply draw and the 400-ply cap are scored inside
  the search.
- **Evaluation:** incremental material + piece-square tables, king
  value 175, a house-style trade term, and one combined mobility pass
  over both colours at the leaf.

## Measured results (local, pre-submission)

- Think-stream replay of v2's real local trial (identical 804-move
  stream): v3/v1 think ratio **0.913×** → projected server total
  ≈ **182 s = 50% of the 360 s clock**, finishing with ~178 s spare.
- Head-to-head vs the v1 engine (this account's first entry): **0.562**
  (W4 D10 L2) over 16 games — v3 beats v1 while thinking less.
- Vs a faithful port of the house baseline (checkers-lite, depth 7):
  **0.917** (W10 D2 L0) over 12 games, level with v2's mark against the
  paid-place baseline. Vs a port of the house depth-8 engine: 0.417.

## Licence

MIT — see `LICENSE`.
