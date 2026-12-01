# Tiny Checkers — submission

A checkers (English draughts 8x8) engine in one 4 KB Python file.

## Engine

`main.py` is the whole engine: bitboard move generation (compulsory
captures, multi-jumps, crowning ends the move), alpha-beta search with
principal variation search, a transposition table, killer and history
move ordering, and an incremental evaluation (man 100 / king 300,
piece-square terms, a trade term). It searches to a fixed node budget
(15,000 nodes a move, 22,500 in the endgame), never to a clock, and
the transposition table is cleared at the start of each game, so a
replay plays the same moves. No model calls; it talks to the contest
env at `MAKEFUN_ENV_URL` only. The readable source is `src.py` (kept
out of the repo); `main.py` is its `makefun compress` packing (LZMA),
3,959 bytes.

## Practice grade (trial-0, grade-local)

24 games, 6 won / 12 drawn / 6 lost, Elo 1267 (v1 was 1079).
No timeouts, 0 moves over 10 s (slowest 487 ms), thinking clock
305.7 of 360 s. Beats the house checkers-lite baseline (depth 7).
