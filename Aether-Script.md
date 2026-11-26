# Aether Script

**Repository milestone classification:** Functional foundation complete · **Operating boundary:** supervised internal alpha

## Purpose and responsibilities

Express workflows, goals and execution intent through .aether scripts.

## Authority boundary

Does not authorize its own execution. Privileged operations require Guardian decisions and the applicable Security checks. This is the authority contract, not proof that every optional integration has been verified.

## Integration and data flow

Primary cooperating systems: Guardian, Security, Coding, Plugins, Runtime. The system exchanges information through the documented interfaces rather than assuming ownership of another subsystem’s state.

## Failure handling

Gate execution before parsing or mutation; enforce strict signature verification when required.

## Implementation and verification

The bounded lightweight runtime is distinct from optional formal grammar paths. See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for current source-bound results. Historical readiness decisions and specification milestones retain their original scope. The classification above follows the [System Index](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/SYSTEM_INDEX.md).

## Technical reference

- [System specification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/Aether_Script_Language_System.md)
- [Readiness decision](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_DECISION.md)
- [System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference) · [Authority and Ownership](https://github.com/AetherraLabs/Aetherra/wiki/Authority-and-Ownership) · [Architecture](https://github.com/AetherraLabs/Aetherra/wiki/Architecture)
