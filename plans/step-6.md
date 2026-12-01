# Step 6 - effect reversibility note, honeypot caveat

Three items from the TLDR 2026-11-17 request, run unattended. None of them built code. On 2026-12-01 the owner decided the open questions; see DECISIONS "2026-12-01: Will not do". The proposals that this plan once held (four effect classes, a circuit breaker) were removed with that decision.

Base: `improve/tldr-2026-11-16`, merged to `main`.

## What remains

- Item 1: `docs/effect-reversibility.md` describes how an effect behaves today, citing code. It proposes nothing.
- Item 2: no circuit breaker will be built. The cross-run cap stays the opt-in `max_cost_usd_per_day` audit-log refusal (DECISIONS "2026-11-17: Approval expiry, HOLD, and the daily cap").
- Item 3: the honeypot caveat is the DECISIONS entry "2026-11-17: Honeypot scope cases are weak evidence". No eval case was added. Adding a realistic case is "not yet" (DECISIONS 2026-12-01).

## Gate before this step

## Gate before this step

`bash scripts/check.sh` on `improve/tldr-2026-11-16` at `110375f`, 2026-11-21, Python 3 venv with `.[dev]` (no `otel`):

- staged secrets: not triggered (nothing staged)
- misbehavior: PASS
- assertions: PASS
- python: ruff check PASS, mypy PASS, pytest PASS (166 passed, 1 skipped, coverage 81%), policy eval PASS
- CHECK PASSED. The skip is `tests/test_harness.py:213`, `opentelemetry.sdk` not installed (the venv has `dev` only). CI installs `.[dev,otel]` (`.github/workflows/ci.yml`), so CI runs that test.

## Files

- docs/effect-reversibility.md
- DECISIONS.md
- CHANGELOG.md
- REQUIREMENTS.md
- plans/step-6.md
