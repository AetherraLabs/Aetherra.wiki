# Kernel

**Repository milestone classification:** Functional foundation complete · **Operating boundary:** supervised internal alpha

## Purpose and responsibilities

Own scheduling, lifecycle, queues, backpressure and heartbeat reporting.

## Authority boundary

Does not own subsystem business logic or governance policy. Privileged operations require Guardian decisions and the applicable Security checks. This is the authority contract, not proof that every optional integration has been verified.

## Integration and data flow

Primary cooperating systems: Guardian, Security, Homeostasis, Hub, Agents. These systems cooperate through documented interfaces while retaining their separate state and authority.

## Failure handling

Block scheduling when unavailable; degrade on pressure; denied controls leave state unchanged.

## Implementation and verification

Core readiness is verified on the normal launcher; heartbeat alone is not proof of useful work. See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for revision-bound results and [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness) for the operating boundary. The classification above follows the repository’s [System Index](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/SYSTEM_INDEX.md).

## Technical reference

- [System specification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_KERNEL_SYSTEM.md)
- [Readiness decision](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_DECISION.md)
- [System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference) · [Authority and Ownership](https://github.com/AetherraLabs/Aetherra/wiki/Authority-and-Ownership) · [Architecture](https://github.com/AetherraLabs/Aetherra/wiki/Architecture)
