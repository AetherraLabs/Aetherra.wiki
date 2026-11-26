# Data Flow

## Personal continuity

```mermaid
flowchart LR
 C[Chat request] --> H[Hub ingress]
 H --> E[Engine]
 E --> M[SQLite Memory]
 M --> R[Bounded MiniLM retrieval]
 R --> E
 E --> P[Configured model]
 P --> U[Response]
```

Persisted user statements are retrieved as bounded evidence. Unknown attributes should remain unknown. The November 19 milestone demonstrates recall across process restart; local profile separation is not account isolation.

## Observation and continuity

Measured observations feed Self-Improvement and Maintenance. Memory owns both explicit C2a checkpoints and the merged C2b checkpoint stream. C2b writes a checkpoint, catalog entry and authoritative head together; later processes restore the verified head before observer ticks. Checkpoint and Temporal-history record types are excluded from ordinary chat evidence. Status reads are bounded projections, not authorization or mutation. See [State Continuity](https://github.com/AetherraLabs/Aetherra/wiki/State-Continuity) for fencing, uncertainty and retention boundaries.

## Provenance

Separate observed measurements, proposals, authorization decisions, committed records and verified outcomes. Keep raw private payloads out of ordinary logs. Do not treat fallback generation or historical test results as fresh evidence.

[Personal continuity](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/PERSONAL_CONTINUITY.md) · [Readiness decision](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_DECISION.md)
