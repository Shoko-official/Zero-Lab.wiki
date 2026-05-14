# Useful Commands

This page lists the primary commands used for installing, verifying, and developing within the Zero-Lab environment.

## Installation
Set up the environment in editable mode with all development dependencies.
```bash
python -m pip install -e .[dev]
```

## Verification & Smoke Tests
Quickly verify the integrity of the installation and core logic.
```bash
# Run the built-in smoke test suite
zero-lab smoke-test

# List all currently available game adapters
zero-lab list-games
```

## Testing
Run the comprehensive test suite to ensure architectural and numeric correctness.
```bash
# Run all unit and integration tests
python -m pytest

# Run tests for a specific module (e.g., Chess)
python -m pytest tests/test_chess.py
```

## Development & Quality Control
Maintain project standards for formatting, linting, and type checking.
```bash
# Check for linting issues
ruff check .

# Automatically format the codebase
ruff format .

# Run static type analysis
mypy .
```

## Search & Profiling (Planned)
Future commands for search evaluation and hardware profiling.
```bash
# Benchmark MCTS throughput (Phase 7)
zero-lab profile-search

# Run an evaluation tournament between agents (Phase 3)
zero-lab tournament --agent-a random --agent-b latest
```
