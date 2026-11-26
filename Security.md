# Security

**Repository milestone classification:** Functional complete · **Operating boundary:** supervised internal alpha

## Purpose and responsibilities

Enforce capabilities, sandbox, network and signing policy; maintain audit controls.

## Authority boundary

Does not grant Guardian approval. Privileged operations require Guardian decisions and the applicable Security checks. This is the authority contract, not proof that every optional integration has been verified.

## Integration and data flow

Primary cooperating systems: Guardian, Kernel, Hub, Memory, Plugins. These systems cooperate through documented interfaces while retaining their separate state and authority.

## Failure handling

Reject missing or invalid required security configuration; preserve audit evidence.

## Implementation and verification

A signed artifact is not by itself permission to execute it. The C2b follow-up preserves signed audit verification while reusing a verified prefix only after checking its key, exact bytes and signed boundary; explicit integrity checks still start at genesis. Release signing remains enforced and beta.22’s manifest and distribution hashes were independently verified. These are specific integrity results, not a guarantee that every subsystem is vulnerability-free. See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for revision-bound results and [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness) for the operating boundary. The classification above follows the repository’s [System Index](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/SYSTEM_INDEX.md).

## Technical reference

- [System specification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_SECURITY_SYSTEM.md)
- [Readiness decision](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_DECISION.md)
- [System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference) · [Authority and Ownership](https://github.com/AetherraLabs/Aetherra/wiki/Authority-and-Ownership) · [Architecture](https://github.com/AetherraLabs/Aetherra/wiki/Architecture)
