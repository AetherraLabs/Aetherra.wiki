# Hub

**Repository milestone classification:** Functional foundation complete · **Operating boundary:** supervised internal alpha

## Purpose and responsibilities

Expose HTTP/SSE/WebSocket contracts, authentication boundary, discovery, metrics and readiness.

## Authority boundary

Does not own downstream business logic or approval. Privileged operations require Guardian decisions and the applicable Security checks. This is the authority contract, not proof that every optional integration has been verified.

## Integration and data flow

Primary cooperating systems: Kernel, Guardian, Security, Runtime UI, Maintenance. These systems cooperate through documented interfaces while retaining their separate state and authority.

## Failure handling

Reject failed authentication before dispatch; return bounded unavailable states; distinguish liveness from readiness.

## Implementation and verification

Phase A concurrent observation and Phase B owned heartbeat corrections are integrated. See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for revision-bound results and [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness) for the operating boundary. The classification above follows the repository’s [System Index](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/SYSTEM_INDEX.md).

## Technical reference

- [System specification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_HUB_API_REFERENCE.md)
- [Readiness decision](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_DECISION.md)
- [System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference) · [Authority and Ownership](https://github.com/AetherraLabs/Aetherra/wiki/Authority-and-Ownership) · [Architecture](https://github.com/AetherraLabs/Aetherra/wiki/Architecture)
