# Evaluation

Zero Lab includes reproducible evaluation flows for baseline agents and promotion reports.

## Baseline Evaluation

The baseline harness supports:

- random legal move baseline,
- uniform-search baseline,
- fixed-seed head-to-head matches,
- side alternation,
- JSON-ready reports.

Supported default games:

- Tic Tac Toe,
- Connect Four.

Command:

```bash
zero-lab evaluate --games tic_tac_toe --simulations 4
```

Reports include:

- config,
- seeds,
- games,
- wins,
- losses,
- draws,
- unfinished counts,
- match records,
- limitations.

## Promotion Reports

Checkpoint promotion reports compare a champion descriptor against a candidate descriptor.

Reports preserve:

- champion checkpoint metadata,
- candidate checkpoint metadata,
- commit hashes,
- seed policy,
- match config,
- results,
- candidate Elo confidence interval,
- conservative promotion decision.

Checkpoint file loading is not implemented yet, so callers provide the agents used to represent each checkpoint.

## Chess Showcase

The Chess showcase flow runs legal fixed-seed games through the Chess adapter.

Command:

```bash
zero-lab chess-evaluate --max-plies 4 --simulations 1
```

Reports include:

- color assignments,
- UCI move records,
- final FEN,
- seeds,
- outcomes,
- termination reason,
- baseline scores,
- limitations.

## Current Boundaries

- No heavy Chess training.
- No external engine adjudication.
- No SPRT.
- No full rating ladder.
