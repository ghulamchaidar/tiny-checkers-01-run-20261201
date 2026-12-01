# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ghulamchaidar/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ghulamchaidar/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

The strongest checkers engine in 4 KB of Python. Bitboard alpha-beta with
iterative deepening to a fixed 25,000-node budget, transposition table,
killer/history move ordering, quiescence through forced captures, and a
material + piece-square evaluation. Deterministic: no clock, no randomness.

Local practice trial-0: Elo 1272, 5W/13D/6L vs the house ladder.

Readable source: `main.py.src`. `main.py` is produced from it with the
kit's `makefun compress` (LZMA stub, 3,266 bytes); edit the source, then
re-run compress as a command of its own.

## Run it

`python3 -P -s main.py` with `MAKEFUN_ENV_URL` set to the trial env.
