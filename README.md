# Tiny Checkers — Texel Tapered Engine

[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/feriyansyahlubis/tiny-checkers-20261201-v4/rank.svg)](https://make.fun)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/feriyansyahlubis/tiny-checkers-20261201-v4/reward.svg)](https://make.fun)
[![Badge](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun)

A checkers (English draughts) engine in 4 KB of Python for the
[make.fun](https://make.fun) bounty
`tiny-checkers-01-run-20261201`: the strongest checkers engine in
4 KB of Python.

## Engine

- Bitboard move generation (32 dark squares), compulsory captures
  with full multi-jump sequences, crowning ends the move.
- Negamax with PVS, transposition table, killer + history move
  ordering, LMR, reverse futility pruning, and capture-only
  quiescence search.
- Tapered Texel-style evaluation: material (man 100, king 175)
  plus piece-square tables for men (advancement, centre, back-rank
  guard) and kings (centralisation).
- Iterative deepening to a fixed node budget per move — fully
  deterministic, no clock, no randomness, no model calls.

`main.py` is the whole engine (3,679 bytes, Python 3.13 stdlib
only). It talks to the env at `MAKEFUN_ENV_URL` and plays every
game of the trial.

## License

MIT — see LICENSE.
