# Consciousness

**Delivered integration:** C1, C2a and C2b · **Operating boundary:** supervised internal alpha

## Purpose and responsibilities

Consciousness models perception, attention, appraisal, intentions and reflection as software state. The normal runtime can attach an opt-in observe-only worker after core activation and expose bounded status through the Hub and Runtime Observatory.

This is an engineering component, not evidence of subjective consciousness. Aetherra remains the persistent cognitive system; Lyrixa remains her user-facing persona.

## Authority and data flow

The observer cooperates with Memory, Guardian, Security and the service registry. Memory owns persistence. Guardian decides whether an operation is allowed by governance; Security enforces capabilities, signing and other controls. The observer does not replace the chat Engine, produce final chat replies or authorize autonomous actions.

C2a supports an explicitly selected checkpoint. The merged C2b stream path adds atomic head advancement, fenced writers, periodic saves, exact uncertain-write inspection and governed retention. Both paths validate restoration before the first tick. See [State Continuity](https://github.com/AetherraLabs/Aetherra/wiki/State-Continuity).

## Failure and recovery

Missing, corrupt or denied restoration blocks the selected recovery path. A committed write can remain unacknowledged; status must preserve that uncertainty. Writer takeover can leave a live old runtime without persistence ownership, and no automatic reacquisition is allowed. Retention can pause saves pending an exact one-use approval without conferring execution authority.

The progress follow-up tolerates only the registry's own status-wait expiry, consumes an already-open checkpoint receipt before another synchronous tick, and validates audit data before reusing a cached signed prefix. Original delay causes remain open investigations.

## What is still separate

The standalone TemporalConsciousnessEngine is a bounded experimental analysis component. Its normal-launch observer integration remains pending and is not activated by C1 or C2b. A 660-second released-main continuity check passed within its recorded limits; it does not establish error-free Homeostasis teardown or replace historical live/browser/physical evidence.

## References

- [Runtime observer](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/Aetherra/consciousness/runtime_observer.py)
- [Checkpoint session](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/Aetherra/consciousness/checkpoint_session.py)
- [Merged progress corrections and verification, PR #368](https://github.com/AetherraLabs/Aetherra/pull/368)
- [System specification, with earlier milestone sections](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_CONSCIOUSNESS_SYSTEM.md)
- [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) · [Authority and Ownership](https://github.com/AetherraLabs/Aetherra/wiki/Authority-and-Ownership)
