# Games

Zero Lab uses game adapters to keep search, replay, training, and evaluation game-agnostic.

## Supported Adapters

### Tic Tac Toe

Small deterministic board game used for fast search, replay, batching, and evaluation checks.

### Connect Four

Larger toy domain used for AlphaZero-style evaluation and batch-shape validation.

### Chess

Chess is backed by `python-chess` for legal move generation and terminal outcome detection.

The adapter provides:

- FEN serialization,
- canonical observations,
- AlphaZero-style action encoding,
- legal action masks,
- legal UCI move reconstruction for showcase reports.

The Chess showcase runner records every played ply as UCI plus the resulting FEN, so public reports can be inspected and replayed.

## Adapter Requirements

Every game state must provide:

- deterministic reset from seed,
- legal action generation,
- transition validation,
- terminal detection,
- outcome from a requested player perspective,
- canonical current-player observation,
- compact serialization for replay and reports.

## Current Limitations

- Chess training is not implemented.
- External engine matches are not implemented.
- Opening books are not implemented.
- Showcase evaluation currently uses fixed-seed baseline agents only.
