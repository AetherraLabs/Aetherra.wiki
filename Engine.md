# Engine

**Repository milestone classification:** Functional complete · **Operating boundary:** supervised internal alpha

## Purpose and responsibilities

Coordinate intent, context, reasoning, response generation and governed task submission.

## Authority boundary

Does not approve actions, own persistence, schedule runtime or self-modify. Privileged operations require Guardian decisions and the applicable Security checks. This is the authority contract, not proof that every optional integration has been verified.

## Integration and data flow

Primary cooperating systems: Memory, Guardian, Security, Kernel, Hub, Agents, Homeostasis. These systems cooperate through documented interfaces while retaining their separate state and authority.

## Failure handling

Reject invalid inputs; block missing required components; report degraded optional components and sanitized errors.

## Implementation and verification

Live-model recall is demonstrated in bounded historical runs; fallback is not a live-model pass. See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for revision-bound results and [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness) for the operating boundary. The classification above follows the repository’s [System Index](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/SYSTEM_INDEX.md).

## Technical reference

- [System specification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_ENGINE_SYSTEM.md)
- [Readiness decision](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_DECISION.md)
- [System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference) · [Authority and Ownership](https://github.com/AetherraLabs/Aetherra/wiki/Authority-and-Ownership) · [Architecture](https://github.com/AetherraLabs/Aetherra/wiki/Architecture)
