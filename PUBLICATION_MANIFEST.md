# Public release boundary

This directory is a sanitized publication snapshot. The archival research directory remains the source of truth and is not replaced by this tree.

## Publish

- `README.md`
- `reports/v1-model-behavior-comparison.md`
- `reports/v2.3-model-behavior-comparison.md`
- `specs/benchmark-v1-design.md`
- Sanitized `specs/cursor-capability-audit.md`
- `cases/*/canonical.json`
- `src/cursor_eval/*.py` needed to understand the harness
- `scripts/*.py` for case proofs, fake acceptance, zero-model validation, and preregistration support
- `tests/*.py`
- `registrations/v1-sanitized.json`
- `RESULTS.json`
- `RESULTS-v2.3.json`
- `artifacts/cursor-cli-model-inventory-2026-08-16.txt`
- `pyproject.toml`

The copied adapter, registration, audit, and test files replace machine-specific paths with generic or synthetic paths. The publication copy is not a byte-for-byte replacement for the archival executor.

## Exclude

- `results/runs/**`, including V1 and V2.3 raw stream-json, model responses, event logs, mutation logs, and per-run manifests;
- `results/reservations/**`, including the append-only local ledger and lock;
- original `registrations/v1.json`, because it contains local environment and executor-binding details;
- temporary trial workspaces;
- authentication, session, browser, account, and billing material;
- local shell history, debug traces, Python caches, and virtual environments;
- stale readiness text that predates completed execution;
- absolute Windows and WSL paths;
- secrets, tokens, cookies, authorization headers, and private keys.

## Aggregate policy

`RESULTS.json` contains only derived, sanitized metrics needed to inspect V1 outcomes. `RESULTS-v2.3.json` contains the corresponding sanitized V2.3 aggregate, including derived per-run fields but no raw prompts, raw model responses, session IDs, account identifiers, workspace paths, or credentials. Both are generated from archival run graders and can be independently checked against the archived `results/runs/**` tree.

## Evidence identity

The public reports record the original registration and executor-binding hashes, but do not publish the original registrations or local executor configuration. The exact frozen Cursor model-selection IDs remain public, while canonical underlying provider identity remains explicitly unverified. The V2.3 report also records the unresolved remote-verification condition and the explicit local publication decision.
