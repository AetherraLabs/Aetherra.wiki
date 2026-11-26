# Known Issues

This summary reflects the **November 26, 2026** clean-main closeout. It is a navigation aid, not an accepted-risk decision or a replacement for the development issue register.

| Issue or limitation | What remains unresolved |
| --- | --- |
| **ALPHA-CKPT-001** | The original checkpoint-stop delay's slow operation and cause are unknown. Better error reporting does not close it. |
| **DEV-CKPT-001** | The original extended-run progress gap lacks a proven causal chain. Reproduced mechanisms were fixed, but the historical attribution remains open. |
| **Homeostasis shutdown defect** | All three released-main normal shutdowns logged `Event loop stopped before Future completed`. The same lifecycle defect predates C2b. Checkpoint recovery and process closure succeeded; orderly settlement of every watchdog operation is unproven. |
| **DEV-AUDIT-001 / DEV-OBS-001** | Cold and linear audit costs, and aggregate runtime-status limitations, remain open follow-ups recorded by the checkpoint investigation. |
| **Advisory license validator** | The unchanged validator rejects Pillow's HPND expression because its curated identifier list omits HPND. Advisory handling leaves CI green; that is not a validator pass. Separate enforced license policy and signing checks passed. |
| **GUI build size** | The existing large-chunk warning remains performance debt. Build and lint passed. |
| **Incomplete feature coverage** | The full suite retained 38 skips, including optional STORM persistence. Alternate installation graphs and optional subsystems require separate evidence. |
| **Historical acceptance boundaries** | Live-model, browser, physical-keyboard and extended-run results have not been rerun on released main. |

The Homeostasis error is a real teardown defect, not harmless log noise. Its source stops the watchdog event loop while its coroutine is unfinished. Successful checkpoint acknowledgements and zero process exits do not establish that every watchdog operation drained, and this defect does not explain the original checkpoint-delay incidents.

## Investigation practice

Preserve observed results, source revisions, sanitized stage codes, monotonic timing and ownership/drain evidence. Distinguish a committed database write from an accepted receipt. After uncertainty, use exact recovery evidence and the documented operator procedure; do not invent success, automatically retry a checkpoint or relax deadlines.

Close an investigation only with supported causal evidence and verified correction, or a separately reviewed disposition. Passing reruns alone are insufficient. Development issues and runtime incidents remain separate records.

## References

- [Development issue register](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/DEVELOPMENT_ISSUES.md)
- [Latest integration closeout and retained limitations, PR #368](https://github.com/AetherraLabs/Aetherra/pull/368)
- [Homeostasis shutdown implementation](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/Aetherra/homeostasis/homeostasis_integration.py)
- [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) · [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness)
