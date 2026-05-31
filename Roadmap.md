# Roadmap

The roadmap is staged so correctness, reproducibility, and public contracts are established before scale work.

## Completed Foundation

- Package structure and CLI.
- Runtime config, logging, and deterministic seeding.
- Game adapters for Tic Tac Toe, Connect Four, and Chess.
- AlphaZero and MuZero model contracts.
- AlphaZero PUCT search.
- Self-play replay records and replay summaries.
- AlphaZero training batches.
- PyTorch tensor adapters and AlphaZero losses.
- Baseline evaluation harness.
- Checkpoint promotion reports.
- Batched inference path and latency measurement.
- Chess showcase evaluation.

## Near-Term Work

- Checkpoint file format and loading.
- Model-backed evaluation agents.
- Persistent run directories for public reports.
- More complete training loop integration.
- Larger reproducible evaluation schedules.

## Later Work

- SPRT and fuller rating ladders.
- Distributed self-play actors.
- Reanalyze.
- MuZero search and training path.
- Hardware profiling dashboards.
- Native search storage if profiling justifies it.

## Guiding Principle

Do not optimize or distribute behavior before the reference path is stable, tested, and documented.
