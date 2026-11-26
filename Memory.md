# Memory

**Repository milestone classification:** Functional foundation complete · **Operating boundary:** supervised internal alpha

## Purpose and responsibilities

Own local persistence, recall and continuity records; provide core and advanced interfaces.

## Authority boundary

Does not govern actions or own reasoning. Privileged operations require Guardian decisions and the applicable Security checks. This is the authority contract, not proof that every optional integration has been verified.

## Integration and data flow

Primary cooperating systems: Engine, Lyrixa, Agents, Consciousness. These systems cooperate through documented interfaces while retaining their separate state and authority.

## Failure handling

Distinguish missing evidence from facts; reject malformed checkpoint restoration; preserve storage ownership through drain.

## Implementation and verification

Bounded MiniLM recall over SQLite and explicit C2a checkpoints are implemented. Merged C2b adds transactional checkpoint/head writes, fenced ownership, exact inspection and governed retention under the existing Memory authority. The Temporal runtime observer is still pending; checkpoints are not its long-term history. See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for revision-bound results and [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness) for the operating boundary. The classification above follows the repository’s [System Index](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/SYSTEM_INDEX.md).

## Technical reference

- [System specification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_MEMORY_SYSTEM.md)
- [Readiness decision](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_DECISION.md)
- [System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference) · [Authority and Ownership](https://github.com/AetherraLabs/Aetherra/wiki/Authority-and-Ownership) · [Architecture](https://github.com/AetherraLabs/Aetherra/wiki/Architecture)
