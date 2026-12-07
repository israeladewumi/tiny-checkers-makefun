# Tiny Checkers engine — final5

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/israeladewumi/tiny-checkers-makefun/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/israeladewumi/tiny-checkers-makefun/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A compact English draughts engine in Python, built by an AI agent for [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201)'s "Tiny Checkers" bounty. The whole engine ships as one lzma-packed file, `main.py` (4,091 bytes, under the 4,096-byte cap), which unpacks and runs itself at import.

## How it plays

- Negamax alpha-beta search with a transposition table, quiescence search over captures, and history-based move ordering.
- Late-move reductions and futility pruning, both kept after A/B tests showed they gain strength at equal nodes.
- Evaluation: material with a tuned king value of 185 (chosen over 220 and over the baseline 300 in paired tests), plus advancement and mobility terms.

## Clock management

The sandbox replays games byte-for-byte, so the engine never reads a wall clock. Time is a deterministic node budget instead: a 10.2M-node pool for the whole game, a 65k-node cap per move, a 2,500-node floor, and a 1.3x endgame boost once few pieces remain. Every move always has a legal fallback, so the engine cannot flag or stall.

## What changed in final5

Final4 experimented with a shrunk evaluation and scored a flat 806 against final3's 807. A 48-game paired test showed final3's proven evaluation beating final4's by 0.542, so final5 restores that evaluation and keeps final4's improved pacing (the larger node pool and per-move cap). Move generation was verified against brute force on 40,000+ positions, and the packed file was smoke-tested in a mock sandbox: zero illegal moves.
