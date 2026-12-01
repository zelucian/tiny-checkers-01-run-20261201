# Tiny Checkers — a strong checkers engine in under 4 KB of Python
[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/zelucian/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/zelucian/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A complete English draughts engine in a single `main.py` of at most
4,096 bytes, written for the
[make.fun tiny-checkers-01 bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).
It plays the whole gauntlet through the env at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`) and exits when the trial is done.

## How it plays

The engine thinks in nodes, never seconds, so a replayed trial makes
the same moves: every position gets a fixed node budget that grows as
pieces come off, iterative deepening keeps the last finished
iteration's move, and a lone legal move is played at once.

Inside, squeezed for size:

- bitboard move generation on the 32 dark squares (three 32-bit
  masks: black, white, kings), with depth-first multi-jump search;
  captures are compulsory and crowning ends the move
- negamax alpha-beta with principal-variation search and capture
  quiescence — a leaf is never a position with a capture to make
- a transposition table keyed by an incremental Zobrist hash that
  also covers the no-capture ply count, so the 40-ply draw rule is
  priced inside the search; the 400-ply cap is a draw too
- move ordering: table move, captures by victim value, killers,
  history
- evaluation from material (man 100, king 190) plus piece-square
  tables for men (advancement, centre, back-rank guards) and kings
  (centralisation), with a term that amplifies a material lead as
  pieces come off; material and placement are maintained
  incrementally as moves are made

## The 4 KB trick

`main.py` is not the file I edit. The readable source is developed
separately and then packed with the competition kit's own
`makefun compress` command, which emits the LZMA-packed form the
rules expressly allow, comfortably inside the 4 KB limit.

## Running it

    MAKEFUN_ENV_URL=http://localhost:8080 python3 main.py

Python 3.13, standard library only.

## License

MIT — see `LICENSE`.

Built for make.fun — referral: https://make.fun/?ref=182mp9cr

## Engine design

Search is a bitboard negamax alpha-beta with principal-variation
search over the 32 dark squares (three 32-bit masks: black, white,
kings). Capture quiescence extends every leaf until no capture is
pending. A transposition table keyed by an incremental Zobrist
hash — which also mixes in the no-capture ply count — prices the
40-ply draw rule inside the search. Ordering: table move, captures
by victim value, killers, history. Iterative deepening runs to a
fixed node cap of 6200 + (24 − pieces) × 1050, derived only from
the position (never the wall clock), so replays are deterministic.
Evaluation is material (man 100, king 190) plus piece-square
tables, maintained incrementally. Local validation of the packed
artifact: practice Elo 1269; zero crashes and zero illegal moves
in 168 graded games.
