# Memory and Knowledge

Memory owns durable records and retrieval. It does not grant permission or guarantee that a stored statement is true. The supported personal-recall path uses the existing SQLite core and bounded CPU MiniLM ranking over earlier user statements.

## Retrieval and reply evidence

The normal full launcher's Hub route checks Security and Guardian, then calls the Engine. The Engine stores the user message, obtains a receipt, retrieves earlier evidence and supplies a bounded context to the component that actually generates the reply.

Current-message exclusion and filtering of assistant replies and question-only turns reduce misleading recall. Sentence filtering is heuristic, not general fact extraction. Ranking selects at most three relevant records; the entire store is not attached to each prompt. Stored record IDs and content connect a write to later retrieval and generation.

Personal continuity and Consciousness checkpoints share existing Memory authority but use distinct paths. Internal checkpoint and Temporal-history records must remain outside personal chat evidence.

## Verified examples and their revisions

| Evidence | Scope |
| --- | --- |
| November 19 personal-continuity milestone, `3eff802d` | Nine runtime processes and 35 GPT-4o turns with no fallback; retrieved IDs and actual provider evidence matched stored content |
| November 25 progress-hardening source, `4d9c8f8e` | Ten GPT-4o turns with no fallback; synthetic write, restarted recall and provider input were correlated |
| November 26 released main, `56623003` | Fresh-process recall using real Memory and a deterministic context-derived responder; original record reached generation without fallback; missing information and a separate profile were checked |

These results have different source bindings. The released-main check is not a new live-model pass. Separate local data directories establish storage isolation, not account isolation. No result establishes general semantic accuracy or unrestricted multi-user isolation.

## Advanced memory and limits

STORM is a feature-flagged advanced retrieval design. Conceptual, episodic, narrative and QFAC mechanisms are documented separately from the demonstrated classical chat path. STORM or quantum retrieval should not be credited as the mechanism proven by personal-continuity tests; the latest full suite still skips optional STORM persistence coverage.

Conflicting statements, correction semantics, privacy, retention and retrieval quality need continued evaluation. Provider unavailability can produce an explicitly marked fallback; a plausible fallback is not evidence that durable recall or live generation succeeded.

## References

- [Personal continuity path, commands and original evidence](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/PERSONAL_CONTINUITY.md)
- [Memory system specification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_MEMORY_SYSTEM.md)
- [Later source-bound recall and integration results, PR #368](https://github.com/AetherraLabs/Aetherra/pull/368)
- [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) · [Memory](https://github.com/AetherraLabs/Aetherra/wiki/Memory) · [Temporal State Evolution](https://github.com/AetherraLabs/Aetherra/wiki/Temporal-State-Evolution)
