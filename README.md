# Tiny Checkers Engine

An 8x8 English draughts engine in 4 KB of Python, built for the make.fun
bounty "The strongest checkers engine in 4 KB of Python".

`main.py` is the whole engine: negamax with PVS, a transposition table,
killer moves, a history heuristic, capture-only quiescence and iterative
deepening under a fixed node budget, so play is fully deterministic.
It talks to the game environment at `MAKEFUN_ENV_URL`.

Local grade (kit `grade-local`, 24 games vs the house ladder): Elo 1050-1106.
