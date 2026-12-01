# Effect reversibility today

This describes what the code does now. Nothing here is proposed. Effect classes (a reversibility flag on `perform_effect`) will not be built; see DECISIONS "2026-12-01: Will not do". Line numbers are from `main` at the time of writing.

## What an effect is

- An effect has one property, `mutating: bool`. `perform_effect(name, key, *, mutating, now=None)` (`harness/lifecycle.py:276`) and `commit_effect(...)` (`:292`) take it. `fail_effect` (`:304`) has no `mutating` parameter and is legal only from `approved`.
- A mutating effect is legal only from `approved`. A non-mutating one is legal from `gated`, `approved` or `done` (`_check_effect`, `:321-336`).
- `approved` can be reached by a policy actor (`policy:<rule>`, `_validate_actor`, `:122-130`) unless the decision set `require_human`, in which case policy is refused (`approve`, `:249`). So "mutating" means "needs an approval", not "needs a person". Example: `settle_runbook` approves `write-runbook` as `policy:runbook-sections` (`agents/runbook_gen.py:239`), and the CLI then performs it with `mutating=True` (`:424-427`).
- The PR comment is posted with `mutating=False` (`agents/pr_reviewer.py:362-364`), so it is legal from `done`. GitHub keeps the comment. The harness cannot remove it.
- The machine stores only `effects: dict[name, key]` (`:148`, written at `:301`) and `effect_attempts` (`:149`, `:312`). Both are persisted by `to_dict` (`:375`) and `LifecycleStore.save` (`harness/store.py:30-38`, atomic replace). There is no undo record, no compensation, and no reverse transition in `_TRANSITIONS` (`:40-52`).
- The owner of `effects` is `RunMachine`: only its methods write it, and the caller thread that holds the machine is the only writer (`plans/step-5.md`, "Shared state"). Two processes on one snapshot file can still race on `save`; nothing locks it.
- `deploy-risk` performs no effect through the machine (`agents/deploy_risk.py` has no `perform_effect` call).

## How the fake effect scenarios behave today

Scenarios are in `tests/fake_effects.py` (`EffectScenario`, `apply`).

- SUCCESS: the effect runs once and is committed.
- TIMEOUT_AFTER_COMMIT: committed, then the provider raises. The machine already holds the key, so a retry with the same key does not run again (`perform_effect` returns False).
- PARTIAL: `fail_effect`, no commit. No key is recorded. A retry with the same key is allowed up to `max_effect_attempts`.
- DUPLICATE: the outside system already holds the key. The machine commits without running the effect.
- LATENT: committed, but not visible until `reconcile(key)`.

Every scenario is a dispatched effect. The machine does not undo, compensate or cancel any of them.
