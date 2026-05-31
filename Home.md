# Zero Lab Wiki

<p align="center">
  <img src="https://github.com/Shoko-official/Zero-Lab/blob/main/assets/logo/zero-lab.png?raw=true" width="100%">
</p>

## Project Objective

Zero Lab is a hardware-aware research and engineering platform for AlphaZero, MuZero, and modern tree-search reinforcement learning systems.

The current repository is in a correctness-first AlphaZero phase. It provides deterministic game adapters, AlphaZero PUCT search, self-play replay records, trainer-facing batches, PyTorch tensor boundaries, losses, fixed-seed evaluation reports, checkpoint promotion metadata, batched inference, and a public Chess showcase evaluation flow.

## Current Capabilities

- Installable Python package with typed modules.
- Runtime config, logging, and deterministic Python seeding.
- Game adapters for Tic Tac Toe, Connect Four, and Chess.
- AlphaZero and MuZero model contracts.
- AlphaZero PUCT search and visit-count policy targets.
- Optional batched inference across independent search roots.
- Self-play JSONL replay generation and replay summaries.
- AlphaZero training batch collation.
- PyTorch-ready AlphaZero batches and loss helpers.
- Baseline evaluation reports for Tic Tac Toe and Connect Four.
- Checkpoint promotion reports with candidate Elo confidence intervals.
- Chess showcase reports with legal UCI move records and final FENs.

## Current Boundaries

Not implemented yet:

- Heavy Chess training.
- Checkpoint file loading and model restoration.
- Distributed self-play workers.
- External engine adjudication.
- SPRT and full rating ladders.
- Native MCTS storage or accelerator-specific inference kernels.

## Navigation

- [[Architecture]]
- [[AlphaZero]]
- [[Evaluation]]
- [[Games]]
- [[Commands]]
- [[Engineering]]
- [[Roadmap]]

## Project Links

- [Main Repository](https://github.com/Shoko-official/Zero-Lab)
- [README.md](https://github.com/Shoko-official/Zero-Lab/blob/main/README.md)
- [Repository Docs](https://github.com/Shoko-official/Zero-Lab/tree/main/docs)
