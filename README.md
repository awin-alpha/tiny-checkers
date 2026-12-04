# Tiny Checkers — a 4 KB English draughts engine

[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/awin-alpha/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/awin-alpha/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A self-contained English draughts (8x8 checkers) engine in `main.py`
(Python 3.13, standard library only), written for the make.fun bounty
[Tiny Checkers](https://make.fun/bounty/tiny-checkers-01-run-20261201).
It plays the house ladder through the env at `MAKEFUN_ENV_URL`.

How it plays:

- Bitboard move generation with compulsory captures and multi-jump
  sequences; crowning ends the move, as the rules require.
- Negamax search with PVS alpha-beta pruning, a transposition table and
  capture-only quiescence, run by iterative deepening to a fixed node
  budget — never a clock, and no randomness, so a replay plays the same
  moves.
- Evaluation: material (man 100, king 175), piece-square tables for men
  and kings, mobility, and an endgame material-lead scaling.

`main.py` is the whole engine: 2,786 bytes as committed, packed by
`makefun compress` from its readable source.

## Local grade

Graded with the kit's local grader (one practice trial, 24 games against
the house ladder, replayed from its cassette):

- This entry: Elo 1065 (W2 / D19 / L3), replay-consistent.
- House baseline (a checkers-lite port): Elo 469.

The margin over the baseline comes mostly from not losing. The first
version reset its node budget on every iterative-deepening pass and died
on time; the final engine carries one global 12,000-node budget across
all passes, so every move stays well inside the limit (worst move seen:
0.31 s). A men-only mobility term fixed the passive endgame squeezes
that cost the first version its three losses.
