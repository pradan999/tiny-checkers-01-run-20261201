# Tiny Checkers Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/pradan999/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/pradan999/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A checkers (English draughts 8x8) engine in one 4 KB Python file for the
[make.fun competition](https://make.fun/c/tiny-checkers-01-run-20261201).

`main.py` is the whole engine: bitboard move generation (compulsory
captures, multi-jumps, crowning ends the move), alpha-beta search with
principal variation search, a transposition table, killer and history
move ordering, quiescence through forced captures, and an incremental
evaluation (man 100 / king 300, piece-square terms, a trade term).
It searches to a fixed node budget (15,000 nodes a move, 22,500 in the
endgame), never to a clock, so a replay plays the same moves. The
transposition table is cleared at the start of each game, so a replay
of one game starts from the same table as the live trial did.
It talks to the contest env at `MAKEFUN_ENV_URL` only and makes no
model calls. The readable source is `src.py` (not committed); `main.py`
is the `makefun compress` packing of it (LZMA), 3,959 bytes.
