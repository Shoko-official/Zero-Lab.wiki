# Architecture

Zero Lab is organized around small contracts that can be tested independently before higher-throughput infrastructure is added.

## Module Map

- [core](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/core): Runtime config, logging, and deterministic seeding.
- [games](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/games): Game contracts and adapters for Tic Tac Toe, Connect Four, and Chess.
- [models](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/models): AlphaZero and MuZero model interfaces.
- [search](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/search): AlphaZero search, evaluators, policy targets, and batched inference.
- [self_play](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/self_play): AlphaZero self-play episode generation.
- [replay](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/replay): Replay records, JSONL storage, summaries, and dataset streaming.
- [training](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/training): AlphaZero batches, PyTorch tensor adapters, and loss helpers.
- [evaluation](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/evaluation): Baseline agents, match reports, promotion reports, Elo intervals, and Chess showcase reports.

## Game Contract

Every game state exposes:

- current player,
- action size,
- terminal status,
- legal action mask,
- legal action list,
- state transition by action,
- canonical observation,
- outcome from a player perspective,
- stable serialization.

This keeps search, replay, training, and evaluation independent from concrete games.

## Search Boundary

AlphaZero search owns:

- PUCT selection,
- expansion through evaluator priors and values,
- value backup,
- visit-count policy output,
- optional batching across independent roots.

Games own legality and transitions. Models own policy logits and value estimates. Training consumes replay-derived targets rather than search internals.

## Data Flow

```text
GameState -> AlphaZeroSearch -> self-play EpisodeRecord
EpisodeRecord -> replay JSONL -> AlphaZeroSample
AlphaZeroSample -> training batch -> PyTorch tensors
Search/evaluation outputs -> JSON-ready reports
```

## Design Rule

The Python path is the reference implementation. Native storage, accelerator-specific inference, distributed actors, and lower-level optimization should preserve this behavior and arrive only after profiling identifies a real bottleneck.
