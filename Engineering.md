# Engineering Standards

## Quality Gates
Every contribution must adhere to the following standards:
- Consistent formatting and linting.
- Static type checking.
- Comprehensive unit tests for new logic.
- Documentation updates for any change in public behavior.

## Performance Requirements
Performance-sensitive changes must include:
- Baseline and new measurements.
- Description of the testing hardware.
- Configuration snapshot used for the benchmark.
- Assessment of regression risks.

## Hardware Strategy
- Stage 1: Focus on correctness and instrumentation.
- Stage 2: Implement inference batching before kernel optimization.
- Stage 3: Use mixed precision and torch.compile for stabilized models.
- Stage 4: Move critical bottlenecks (e.g., MCTS loops) to native code only after profiling.
