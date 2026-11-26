# State Continuity

State continuity preserves bounded internal software state across process boundaries. Conversational recall, recovery checkpoints and meaningful temporal history have different purposes.

**C2b is merged in released main `56623003`.** The observer remains opt-in and observe-only. It uses existing Memory; it does not generate Lyrixa's replies or gain action authority.

## Write, select and restore

C2a's explicit checkpoint-handle path remains available. C2b adds a configured stream with an explicit initial `create` or subsequent `resume` choice. Creating an existing stream conflicts; resuming a missing stream blocks. There is no similarity search, “newest-looking row” selection or older-valid fallback.

```mermaid
flowchart LR
 T[Completed tick] --> A[Guardian and Security checks]
 A --> W[Memory transaction: payload, catalog and head]
 W --> R[Accepted receipt]
 W --> H[Exact durable head]
 H --> F[Authorized resume and writer fencing]
 F --> V[Validate and restore before first tick]
```

Memory atomically inserts the immutable checkpoint and commit metadata while advancing the exact expected head. A monotonic writer epoch fences an older writer after takeover. Takeover does not prove the other process is dead; it learns ownership was lost on a later fenced operation. It cannot reacquire automatically.

A durable commit and an accepted receipt are distinct. A late or uncertain completion is not silently acknowledged. Recovery can inspect the exact original attempt after acquiring a new fenced epoch. Corrupt or denied restoration blocks before ticks, rather than substituting guessed state.

## Saving, retention and time

| Supervised-alpha setting | Default |
| --- | --- |
| Minimum save interval | 300 seconds |
| Recent checkpoints retained | 10 |
| Maximum payload | 64 KiB |
| Maximum save attempt | 1 second |
| Orderly-stop budget | 2 seconds |

The interval is a scheduling minimum, not a promise of wall-clock durability. Retention protects the current head, recent generations and the active restore pin. Pruning requires a matching one-use Guardian approval; a refusal can pause saves while observation continues under its existing policy. Use the [supervised retention procedure](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/CHECKPOINT_RETENTION.md); do not bypass approval.

Checkpoint retention is not temporal-history retention. Ten regularly spaced snapshots span roughly 45 minutes from oldest to newest, with possible delays and older protected pins. Temporal history remains a separate pending integration.

Status preserves session timestamps, recovery method/outcome, writer ownership and save acceptance. The gap since the prior verified observation is a **host-wall-clock estimate**, not exact offline duration. C2b does not invent intervening observations or experiences.

## Evidence and limits

The released-main check observed two periodic acknowledgements in 660 seconds, then exact generation-3 restoration under epoch 2 before its first tick and an accepted generation-4 stop. Four committed records do not prove ten-record pruning. The pre-existing Homeostasis shutdown error remains documented.

See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence), [Known Issues](https://github.com/AetherraLabs/Aetherra/wiki/Known-Issues) and [Temporal State Evolution](https://github.com/AetherraLabs/Aetherra/wiki/Temporal-State-Evolution).

## Implementation references

- [Memory stream transactions and inspection](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/Aetherra/aetherra_core/memory/checkpoint_stream.py)
- [Observer checkpoint session and status](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/Aetherra/consciousness/checkpoint_session.py)
- [Approved contract, historical design wording](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/superpowers/specs/2026-11-24-phase-c2b-checkpoint-contract-design.md)
