# tiny-checkers-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/sandiwahyudi19/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/sandiwahyudi19/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4,096 bytes of Python: an alpha-beta search to a fixed budget of 30,000 nodes a move, with piece-square evaluation (advancement, centralisation and back-rank guard terms) and an endgame-weighted material term, playing 8x8 English draughts against the house ladder through the trial env. The engine is a single compressed file: `main.py` unpacks and runs the full source with the standard library only, deterministically, with no clock and no randomness. Practice trials measured Elo around 1300 on the house ladder.

## Run it

```sh
MAKEFUN_ENV_URL=<trial env URL> python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=steady-finch-72&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
