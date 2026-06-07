# Quality and Maintenance

AIppocampus treats tests, benchmarks, and health reports as evidence, not as
marketing. A green command matters only when it covers the claim being made.

## Test Tiers

| Tier | Use |
| --- | --- |
| `quick` | Fast local feedback |
| `pr` | Default pull request gate |
| `full` | Broader release or refactor confidence |
| `benchmark` | Measurement and regression evidence |

For ordinary repository changes, the fast deterministic path is:

```sh
python tools/aippocampus/docs/check_docs_health.py --json
python tools/aippocampus/run_tests.py --tier pr
```

For release or broad refactor claims, use the full tier or the specific slow
benchmark tier that owns the changed surface.

## Benchmarks

The benchmark suite is a baseline capture tool, not a product quality
certificate. It should report known misses honestly instead of reclassifying
unfinished behavior as success.

Use benchmarks to answer:

- Did recall get better or worse on this fixture?
- Did false positives increase?
- Did privacy or knowledge-pollution boundaries regress?
- Which route needs a stronger source-backed check?

## Health Reports

Health diagnostics answer whether clean source, indexes, segments, logs,
registry state, and related artifacts are fresh enough for the current
workspace.

Health commands should be read-only unless the user chooses an explicit repair
or apply route.

## Maintenance

Maintenance should follow a simple loop:

1. Diagnose current state.
2. Plan concrete actions.
3. Run bounded repair.
4. Diagnose again.

Do not silently archive, delete, or publish private memory data as part of
routine health checks.

## Source Trail

- [Maintenance and Operations](https://github.com/Sapientropic/AIppocampus/blob/main/skills/aippocampus/references/maintenance-and-operations.md)
- [Public Readiness Verification](https://github.com/Sapientropic/AIppocampus/blob/main/docs/evidence/readiness/public-readiness-verification.md)
- [Benchmark Evidence Map](https://github.com/Sapientropic/AIppocampus/blob/main/docs/evidence/benchmark-evidence-map.md)
- [Release Checklist](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/release-checklist.md)
