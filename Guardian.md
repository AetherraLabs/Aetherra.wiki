# Guardian

**Repository milestone classification:** Functional complete · **Operating boundary:** supervised internal alpha

## Purpose and responsibilities

Evaluate intent, risk, policy, approval and containment.

## Authority boundary

Does not execute the approved operation. Privileged operations require Guardian decisions and the applicable Security checks. This is the authority contract, not proof that every optional integration has been verified.

## Integration and data flow

Primary cooperating systems: Security, Kernel, Homeostasis, Self-Improvement, Agents. These systems cooperate through documented interfaces while retaining their separate state and authority.

## Failure handling

Deny or require approval before privileged mutation; retain sanitized decision evidence.

## Implementation and verification

An allow decision is not proof that execution or verification succeeded. The C2b merge review hardened active-containment checks at checkpoint boundaries and one-use approval consumption under an OS-backed ledger lock. A consumed approval alone still does not establish a durable checkpoint or prune outcome. See the [retention contract](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/CHECKPOINT_RETENTION.md) and [merge review](https://github.com/AetherraLabs/Aetherra/pull/368). See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for revision-bound results and [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness) for the operating boundary. The classification above follows the repository’s [System Index](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/SYSTEM_INDEX.md).

## Technical reference

- [System specification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_GUARDIAN_SYSTEM.md)
- [Readiness decision](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_DECISION.md)
- [System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference) · [Authority and Ownership](https://github.com/AetherraLabs/Aetherra/wiki/Authority-and-Ownership) · [Architecture](https://github.com/AetherraLabs/Aetherra/wiki/Architecture)
