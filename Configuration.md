# Configuration

Configuration belongs to the selected runtime profile. Use the [operator runbook's disposable-profile procedure](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_OPERATOR_RUNBOOK.md#start-the-full-runtime-in-a-disposable-profile) to establish the launcher JSON, policy/state directories and shell environment. Keep the pinned retrieval-model cache path from [Installation](https://github.com/AetherraLabs/Aetherra/wiki/Installation).

## Keep authority explicit

Use synthetic data and narrow, reviewed permissions. Keep Guardian enforcing, capability enforcement, strict script/signing checks and audit enabled. Homeostasis and Maintenance remain observation/proposal integrations in the supervised profile. A requested mode is not proof of effective mode: inspect status after launch.

Chat authentication and privileged Hub control authentication are distinct configuration concerns. Configure tokens in the local runtime environment; never commit them, provider keys, local databases or raw conversation logs. Profile directory separation is **storage isolation**, not account authentication.

## Consciousness and checkpoint opt-ins

C2b automatic checkpoint streams are now merged. They are not enabled merely by installing or launching Aetherra.

| Setting | Current contract |
| --- | --- |
| `consciousness_enabled` | JSON boolean; observer is off by default |
| `consciousness_mode` | `observe` for this integration |
| `consciousness_tick_hz` | Finite rate from 0.1 to 5 |
| `consciousness_continuity.enabled` | Separate persistence opt-in; requires the observer |
| `restore_checkpoint_id` | Exact legacy C2a handle, or null |
| `consciousness_continuity.automatic.enabled` | Explicit boolean for C2b |
| `automatic.stream_id` | Exact 32-character lowercase hexadecimal stream ID |
| `automatic.start_mode` | `create` for a new stream; `resume` for its persisted stream |
| `automatic.save_interval_seconds` | Integer 30–86,400; default 300 |
| `automatic.retain_checkpoints` | Integer 2–100; default 10 |

Automatic mode requires persistence enabled and a null legacy restore handle. Invalid types, unknown keys and incompatible combinations fail closed. Resume uses the same stream and persisted profile; it does not silently create a missing head. Exact uncertain-attempt recovery uses the recorded descriptor, not a guessed checkpoint ID.

These fields do not grant the Guardian or Security permissions required by an operation. Review the [C2b contract](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/superpowers/specs/2026-11-24-phase-c2b-checkpoint-contract-design.md) and use the repository's [automatic-stream verification harness](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/tools/alpha_consciousness_smoke.py) for a disposable verification exercise. Do not hand-edit a recovery descriptor or disable a denial.

See [State Continuity](https://github.com/AetherraLabs/Aetherra/wiki/State-Continuity) for atomic writes, writer ownership, recovery and retention, and [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for what was actually checked.

## Source references

- [Observer configuration parser](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/Aetherra/consciousness/runtime_observer.py)
- [Automatic stream and recovery configuration](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/Aetherra/consciousness/checkpoint_session.py)
- [Control authentication](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/aetherra_hub/services/control_auth.py)
