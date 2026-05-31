# Commands

## Installation

```bash
python -m pip install -e .[dev]
```

## Runtime Smoke Checks

```bash
zero-lab smoke-test
zero-lab list-games
zero-lab show-config
```

## AlphaZero Search

```bash
zero-lab search-demo --simulations 16
```

## Self-Play And Replay

```bash
zero-lab self-play-demo --simulations 4 --output runs/self-play/tic-tac-toe.jsonl
zero-lab replay-summary runs/self-play/tic-tac-toe.jsonl
zero-lab replay-batch-summary runs/self-play/tic-tac-toe.jsonl --batch-size 32
```

## Evaluation

```bash
zero-lab evaluate --games tic_tac_toe --simulations 4
zero-lab evaluate --games tic_tac_toe connect_four --games-per-side 2 --seed 7
```

## Chess Showcase

```bash
zero-lab chess-evaluate --max-plies 4 --simulations 1
zero-lab chess-evaluate --output runs/evaluation/chess-showcase.json
```

## Verification

```bash
python -m pytest
python -m ruff check .
python -m mypy src tests
```

## Notes

- The commands are intentionally small and reproducible.
- Chess showcase evaluation is a public measurement flow, not a heavy training run.
- Evaluation reports are JSON-ready and include seeds, configs, results, and limitations.
