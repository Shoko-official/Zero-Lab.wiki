# AlphaZero

Zero Lab currently focuses on a correctness-first AlphaZero path.

## Implemented

- Model contract for policy logits and scalar values.
- PUCT search over deterministic `GameState` adapters.
- Legal-action prior normalization.
- Visit-count policy targets.
- Temperature-based action selection.
- Self-play episode generation.
- Versioned replay records.
- Replay dataset streaming.
- AlphaZero training batch collation.
- PyTorch-ready tensor batches.
- Policy, value, and combined AlphaZero losses.
- Optional batched inference across independent search roots.
- Latency measurement for batch evaluation.

## Search

AlphaZero search consumes an evaluator that returns:

- legal-action policy priors,
- value estimate from the current player perspective.

Search returns:

- visit counts,
- action values,
- normalized visit-count policy,
- best action.

The batched path groups independent root leaf evaluations while preserving per-root tree behavior.

## Replay And Training Data

Self-play creates `EpisodeRecord` objects with:

- game name,
- terminal state,
- outcome,
- serialized state per step,
- selected action,
- visit-count policy target,
- value target.

Training helpers turn replay samples into validated AlphaZero batches and PyTorch tensors.

## Current Boundaries

- No checkpoint loading yet.
- No heavy Chess training yet.
- No distributed actors yet.
- No neural checkpoint-backed evaluation agents yet.
