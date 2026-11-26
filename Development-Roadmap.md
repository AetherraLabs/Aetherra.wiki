# Development Roadmap

**Stage 21: supervised internal alpha remains active.** Stage 22, Beta Hardening, and Stage 23, Production Readiness, remain planned. The beta.22 release version does not advance these stages.

This integration snapshot was reconciled on **November 26, 2026**, after the C2b stack and its progress-hardening follow-up merged. The repository roadmap preserves an earlier planning checkpoint; its C2b “implementation pending” text is historical.

| Milestone | Delivered scope and remaining boundary |
| --- | --- |
| [Phase A, #351](https://github.com/AetherraLabs/Aetherra/pull/351) | Merged core readiness, concurrent observation and disabled/observe modes |
| [Phase B, #352](https://github.com/AetherraLabs/Aetherra/pull/352) | Merged Homeostasis diagnosis, Maintenance proposals and Observatory status; no execution authority |
| [C1, #354](https://github.com/AetherraLabs/Aetherra/pull/354) | Merged opt-in observe-only Consciousness worker |
| [C2a, #353](https://github.com/AetherraLabs/Aetherra/pull/353) | Merged explicit checkpoint restoration through existing Memory before the first tick |
| [Checkpoint-stop follow-up, #355](https://github.com/AetherraLabs/Aetherra/pull/355) | Merged command-error reporting correction; the original slow operation remains unexplained |
| C2b, #356–#360 and #362–#367 | Merged atomic head advancement, writer fencing, exact uncertain-write inspection, automatic selection, periodic saves, guarded retention and status |
| [Observer progress follow-up, #368](https://github.com/AetherraLabs/Aetherra/pull/368) | Merged registry-wait, receipt-consumption and verified audit-prefix corrections; bounded clean-main verification completed |
| Temporal runtime observer | Separate pending integration; standalone engine hardening already exists |
| Phase D | Deferred governed optional agency; no new action authority |

The final merge review also repaired active-containment rechecks, atomic one-use approval claims across processes and STOPPING status publication. [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) separates hosted CI, local full-suite results, normal-launch observations and historical live/physical checks.

## Next work

Resolve or explicitly qualify the remaining supervised-alpha gates and the [known issues](https://github.com/AetherraLabs/Aetherra/wiki/Known-Issues), including the Homeostasis shutdown defect. Preserve the unresolved original checkpoint-delay causes as open investigations.

Resume the separate [Temporal State Evolution](https://github.com/AetherraLabs/Aetherra/wiki/Temporal-State-Evolution) integration through existing Memory, Guardian and Security. Operational checkpoint recovery, meaningful temporal history and temporal reasoning remain distinct layers. Checkpoint retention must not become temporal-history retention.

Progress to later stages requires their own reviewed evidence and readiness decision. Passing this stack does not authorize unattended operation, production use or autonomous modification.

## References

- [Repository roadmap, including the earlier planning checkpoint](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/MASTER_ROADMAP.md)
- [Approved C2b contract, historical design snapshot](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/superpowers/specs/2026-11-24-phase-c2b-checkpoint-contract-design.md)
- [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness) · [Known Issues](https://github.com/AetherraLabs/Aetherra/wiki/Known-Issues)
