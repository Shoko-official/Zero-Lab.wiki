# Engineering

## Quality Gates

Every implementation change should pass:

```bash
python -m pytest
python -m ruff check .
python -m mypy src tests
```

## Review Standards

New behavior should include:

- focused tests,
- deterministic seeds where randomness exists,
- clear public contracts,
- JSON schemas or `to_dict` boundaries for reports,
- documentation updates when commands or public APIs change.

## Reproducibility

Evaluation and showcase flows preserve:

- seed policy,
- config values,
- match records,
- limitations,
- deterministic baseline behavior where possible.

## Performance Strategy

Performance work should proceed in this order:

1. Preserve correctness in the Python reference path.
2. Add instrumentation and latency reporting.
3. Batch model inference where behavior remains compatible.
4. Profile real bottlenecks.
5. Move memory-sensitive search or replay paths to native code only with evidence.

## Current Hardware Boundary

The repository has batched inference helpers and latency measurement, but it does not yet include hardware-specific kernels, distributed actors, or accelerator dashboards.
