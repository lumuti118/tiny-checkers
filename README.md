[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201/lumuti118/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)
[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201/lumuti118/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny Checkers

The strongest checkers engine in 4 KB of Python — a make.fun bounty entry.

`main.py` is the whole engine: alpha-beta search with iterative deepening to
a fixed node budget, a transposition table, capture-only quiescence (captures
are compulsory in this dialect, so the search never stands pat on a capture),
and a material + piece-square evaluation. It plays the OpenSpiel dialect of
English draughts: compulsory captures, multi-jumps with the same piece,
crowning ends the move, kings step one square on all four diagonals.

The search is fully deterministic — a fixed node budget, never the clock —
so a trial replays move-for-move.

Practice trials (local, kit env, node budget 10000): Elo 1035 and 1029
(two 24-game trials, mean 1032), no game lost on time.

Bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201
