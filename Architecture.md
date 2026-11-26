# Architecture

![Aetherra — Architecture](https://raw.githubusercontent.com/wiki/AetherraLabs/Aetherra/assets/architecture.png)


Aetherra is a cognitive operating layer on a host computer, not a replacement operating system. Lyrixa presents the system; the Engine coordinates reasoning; Memory owns persistence; Kernel owns lifecycle and scheduling. Guardian decides and Security enforces.

## Explore

- [System Interaction Map](https://github.com/AetherraLabs/Aetherra/wiki/System-Interaction-Map)
- [Runtime Lifecycle](https://github.com/AetherraLabs/Aetherra/wiki/Runtime-Lifecycle)
- [Authority and Ownership](https://github.com/AetherraLabs/Aetherra/wiki/Authority-and-Ownership)
- [Data Flow](https://github.com/AetherraLabs/Aetherra/wiki/Data-Flow)
- [System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference)

The supervised profile connects chat continuity, observation, proposal persistence and observer checkpoint restoration. C2b automatic continuity is now merged: Memory owns atomic checkpoint/head commits and writer fencing; the observer supports periodic saving and validated restart selection. The separate Temporal runtime observer remains pending. [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) records what was exercised on the released source and which checks remain historical.

[Identity specification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/WHO_IS_AETHERRA.md) · [Readiness decision](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_DECISION.md)
