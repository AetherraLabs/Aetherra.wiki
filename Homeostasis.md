# Homeostasis

**Repository milestone classification:** Functional foundation complete · **Operating boundary:** supervised internal alpha

## Purpose and responsibilities

Observe health, diagnose degradation, recommend corrections and verify outcomes.

## Authority boundary

Does not own approval or unrestricted correction authority. Privileged operations require Guardian decisions and the applicable Security checks. This is the authority contract, not proof that every optional integration has been verified.

## Integration and data flow

Primary cooperating systems: Kernel, Memory, Hub, Guardian, Security, Maintenance. These systems cooperate through documented interfaces while retaining their separate state and authority.

## Failure handling

Report missing or stale measurements; keep observation distinct from actuation.

## Implementation and verification

Phase B demonstrates observe-only operation, with no actuation in its recorded exercises. A pre-existing shutdown defect remains: stopping the watchdog event loop while its coroutine is pending can log `Event loop stopped before Future completed`. The November 26 normal-launch checks still completed checkpoint recovery and process closure, but do not prove every watchdog operation drained. See [Known Issues](https://github.com/AetherraLabs/Aetherra/wiki/Known-Issues) and the [merged verification](https://github.com/AetherraLabs/Aetherra/pull/368). See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for revision-bound results and [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness) for the operating boundary. The classification above follows the repository’s [System Index](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/SYSTEM_INDEX.md).

## Technical reference

- [System specification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_HOMEOSTASIS_SYSTEM.md)
- [Readiness decision](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_DECISION.md)
- [System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference) · [Authority and Ownership](https://github.com/AetherraLabs/Aetherra/wiki/Authority-and-Ownership) · [Architecture](https://github.com/AetherraLabs/Aetherra/wiki/Architecture)
