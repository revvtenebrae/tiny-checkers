# Tiny Checkers Engine

A checkers engine in 4 KB of Python for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201)
("The strongest checkers engine in 4 KB of Python, 1 December 2026").

`main.py` is the whole engine: 64-bit bitboards, negamax alpha-beta with a
transposition table, killer moves and history ordering, capture-only
quiescence, and iterative deepening on a fixed node budget (deterministic:
no clock, no unseeded randomness). It plays through the env at
`MAKEFUN_ENV_URL` (`/game`, `/move`, `/resign`).

Original code, written for this bounty. MIT licensed (see LICENSE).
