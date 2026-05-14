# Architecture Design

## Core Modules
The project is organized into stable contracts to ensure modularity and testability.

- [core/](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/core): Configuration, logging, types, and random seed management.
- [games/](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/games): Domain adapters (Base, Toy, Chess).
- [search/](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/search): MCTS implementations (AlphaZero, MuZero, Gumbel).
- [models/](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/models): Neural network architectures and head definitions.
- [self_play/](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/self_play): Actors, batching logic, and matchmaker.
- [replay/](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/replay): Data storage, sampling, and schemas.
- [training/](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/training): Losses, optimizers, and training loops.
- [evaluation/](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/evaluation): Elo estimation, SPRT, and baseline agents.
- [hardware/](https://github.com/Shoko-official/Zero-Lab/tree/main/src/zero_lab/hardware): Profiling, inference kernels, and hardware-aware scheduling.

## Environment Interface
Every game adapter must implement the following:
- Deterministic reset from seed.
- Legal action mask generation.
- State transitions and terminal detection.
- Reward or outcome reporting.
- Canonical player perspective transforms.
- Compact serialization for storage.

## Model Contracts
- AlphaZero: Shared trunk with policy and value heads.
- MuZero: Representation, dynamics, and prediction functions with associated heads.
