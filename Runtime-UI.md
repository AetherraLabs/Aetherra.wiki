# Runtime UI

**Repository milestone classification:** Functional foundation complete · **Operating boundary:** supervised internal alpha

## Purpose and responsibilities

Present bounded read-only state, subsystem profiles and activity metadata through the Cognitive Observatory.

## Authority boundary

Does not approve, execute, mutate or expose raw audit records. Privileged operations require Guardian decisions and the applicable Security checks. This is the authority contract, not proof that every optional integration has been verified.

## Integration and data flow

Primary cooperating systems: Hub, Guardian, Security, Homeostasis, Maintenance, Integration Validation. These systems cooperate through documented interfaces while retaining their separate state and authority.

## Failure handling

Represent missing evidence as unknown; reject invalid queries; clear stale state when disconnected.

## Implementation and verification

The React Runtime Observatory presents checkpoint generation, ownership, recovery and save status without becoming a persistence or approval authority. Forty GUI tests, production build and lint passed on the merged code. Browser interaction evidence remains bound to its earlier revision; it was not rerun on released main. Not every service has runtime evidence. See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for revision-bound results and [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness) for the operating boundary. The classification above follows the repository’s [System Index](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/SYSTEM_INDEX.md).

## Technical reference

- [System specification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_RUNTIME_UI_SYSTEM.md)
- [Readiness decision](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_DECISION.md)
- [System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference) · [Authority and Ownership](https://github.com/AetherraLabs/Aetherra/wiki/Authority-and-Ownership) · [Architecture](https://github.com/AetherraLabs/Aetherra/wiki/Architecture)
