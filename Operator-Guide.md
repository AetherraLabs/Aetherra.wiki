# Operator Guide

Supervised operation means observing the runtime, checking its evidence and retaining the existing policy boundaries. It does not authorize unattended execution.

## Before and during a session

1. Record the source revision and review [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness).
2. Use the documented isolated profile and supported environment. Confirm effective Guardian, Security and signing settings.
3. Start the normal full launcher and inspect JSON readiness, not only an HTTP status code. Distinguish measured health from registry presence.
4. Verify the effective Homeostasis observation mode, Self-Incorporation disabled state and expected absence of actuator execution.
5. Exercise personal recall with synthetic facts, competing records and an intentionally unknown attribute. A credible reply alone does not prove storage, retrieval or live generation.
6. For enabled continuity, inspect ownership, recovery outcome, saved/restored record IDs and actual receipt acceptance in the Observatory.

The Runtime Observatory is read-only. A green lifecycle badge does not grant authority or prove every optional system is healthy.

## Checkpoint operation

C2b preserves operational state through existing Memory. A committed row, a verified durable head and an acknowledged save receipt are distinct observations. Inspect `last_save_acceptance`, `ownership_state`, `recovery_outcome` and the saved/restored identities rather than inferring success from a process exit.

Writer takeover fences an older process. Ownership loss must not be treated as healthy persistence, and the old runtime does not automatically reacquire it. Retention can require approval; a blocked save is not permission to bypass Guardian. Retained checkpoints are not temporal history.

Use [State Continuity](https://github.com/AetherraLabs/Aetherra/wiki/State-Continuity) for recovery behavior. Preserve exact uncertain-attempt evidence and investigate before any retry or manual intervention.

## Stop and restart

Request orderly stop with one Ctrl+C in the launcher terminal. Check final receipt acceptance separately from process exit and listener closure. Keep the UI open to observe unavailable state, then restart the same persisted profile and verify the selected durable record before new ticks.

The latest bounded run verified functional save/restore and zero exits, while retaining a pre-existing Homeostasis watchdog shutdown error. See [Known Issues](https://github.com/AetherraLabs/Aetherra/wiki/Known-Issues). Do not label shutdown error-free or close the original delay incidents from a passing rerun.

Preserve sanitized revision, IDs, timings, status/error codes and process results. Keep raw conversations, keys and databases private. See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for the distinction between harness signals, physical keyboard checks, browser observation and live-model evidence.

## Source references

- [Operator runbook and scoped policies](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_OPERATOR_RUNBOOK.md)
- [Checkpoint contract](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/superpowers/specs/2026-11-24-phase-c2b-checkpoint-contract-design.md)
- [Final merged-main verification](https://github.com/AetherraLabs/Aetherra/pull/368)
