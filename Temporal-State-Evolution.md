# Temporal State Evolution

Temporal State Evolution concerns how internal state and knowledge change over time. It complements recovery checkpoints without replacing them.

## Three distinct layers

| Layer | Current status and responsibility |
| --- | --- |
| Persistent state and recovery | C2a and merged C2b preserve, validate and restore bounded operational state |
| Temporal history | Separate pending runtime integration for meaningful events, transitions, corrections and timestamped evidence under existing Memory |
| Temporal reasoning and evolution | Future integration work to interpret supported history, evaluate outcomes and assess predictions |

Checkpoint retention must not become temporal-history retention. C2b's retained timestamps can describe a gap since the last verified observation; they cannot supply missing experiences or guarantee exact downtime.

## Existing TemporalConsciousnessEngine

The standalone engine was hardened on November 23. It accepts bounded JSON moments with UTC event times, supports bounded predictions and pattern detection, and can explicitly save and restore history through existing file-backed Memory.

Its forecasts, similarity scores and legacy causal-chain names describe deterministic heuristics. They do not establish calibrated probabilities, causation, quantum effects or subjective consciousness. The engine is confined to one event loop and is not the normal chat Engine or personal-recall ranking mechanism.

The normal launcher does not directly initialize this component. Its explicit save/restore interface has no automatic latest selection or automatic save-after-every-moment behavior. C2b's automatic Consciousness checkpoint stream does not change that separate contract. Pending Temporal observer work remains outside released main.

## Next integration boundaries

Connect the existing component through the normal lifecycle without creating another persistence authority. Preserve Guardian decisions, Security enforcement and separate record/retention semantics under Memory.

Distinguish observations, inferences and predictions; event time and recording time; operational time and host-wall-clock estimates. Recognize an offline gap without inventing observations during it. Preserve corrections and evaluate predictions against later verified outcomes.

For example, a verified Tuesday repair between Monday and Wednesday failures separates two incidents. An unverified repair leaves that interpretation uncertain. These are acceptance directions, not claims that future temporal reasoning has already passed.

## References

- [Standalone engine contract and verification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/TEMPORAL_CONSCIOUSNESS_ENGINE.md)
- [TemporalConsciousnessEngine implementation](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/Aetherra/consciousness/quantum/temporal_consciousness_system.py)
- [State Continuity](https://github.com/AetherraLabs/Aetherra/wiki/State-Continuity) · [Development Roadmap](https://github.com/AetherraLabs/Aetherra/wiki/Development-Roadmap) · [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence)
