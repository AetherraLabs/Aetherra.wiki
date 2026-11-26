# Runtime Lifecycle

## Startup

Use the normal full launcher and a disposable supported Windows profile as described in the [Operator Guide](https://github.com/AetherraLabs/Aetherra/wiki/Operator-Guide). Core readiness requires actual registered services; a successful HTTP response alone is insufficient. The opt-in Consciousness observer attaches after core activation. An explicitly selected C2a checkpoint, or the verified durable head selected by a C2b resume, must restore before the first tick. Missing or corrupt evidence blocks restoration; it is not replaced with guessed state.

## Operation

Kernel schedules work; Hub exposes bounded status and transport; Engine coordinates reasoning and Memory retrieval. Homeostasis observes and Maintenance coordinates proposals. Guardian and Security mediate privileged work. Optional components may be degraded or absent without implying core failure.

## Shutdown and restart

C2a requests one checkpoint on orderly observer stop. C2b adds periodic saves (300 seconds by default), atomic head advancement, automatic validated selection on explicit resume, and writer fencing. Committed storage and accepted receipt remain distinct. A missed deadline is not converted into success by a later completion; uncertain work remains owned until drain and is recovered by exact inspection after fencing.

A newer acquisition can fence a still-running older writer. Lost ownership must remain visible; the older runtime must not automatically reacquire. Retention defaults to ten checkpoints and can pause saving when deletion requires Guardian approval. It is not a long-term Temporal-history retention rule. Use the [checkpoint retention procedure](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/CHECKPOINT_RETENTION.md) rather than deleting Memory rows manually.

The November 26 clean-main exercise acknowledged periodic and orderly-stop saves and restored the exact saved head before the first tick. All three processes exited and closed their listeners, but each retained the pre-existing Homeostasis watchdog teardown error. This is functional continuity evidence, not an error-free shutdown claim. See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) and [Known Issues](https://github.com/AetherraLabs/Aetherra/wiki/Known-Issues).

[Operator runbook](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_OPERATOR_RUNBOOK.md) · [Readiness decision](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_DECISION.md)
