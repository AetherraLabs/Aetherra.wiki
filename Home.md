# Aetherra

![Aetherra — Home](https://raw.githubusercontent.com/wiki/AetherraLabs/Aetherra/assets/home.png)

**Persistent Intelligence. Governed Evolution.**

Aetherra is an experimental cognitive operating layer built around persistent memory, reasoning, governed action and recoverable state. **Aetherra is the persistent system; Lyrixa is her user-facing persona.** They are one system with distinct architectural and presentation roles.

This knowledge base explains the software, its operating boundaries and the evidence behind its current milestones. The long-term vision includes adaptation and temporal reasoning; current acceptance remains **supervised internal alpha**. Aetherra does not claim sentience, subjective consciousness or unrestricted autonomy.

## Start here

| Your goal | Read |
| --- | --- |
| Understand Aetherra and Lyrixa | [Introduction](https://github.com/AetherraLabs/Aetherra/wiki/Introduction) · [What Is Aetherra](https://github.com/AetherraLabs/Aetherra/wiki/What-Is-Aetherra) · [History and Origins](https://github.com/AetherraLabs/Aetherra/wiki/History-and-Origins) |
| Install and run the supported profile | [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness) · [Installation](https://github.com/AetherraLabs/Aetherra/wiki/Installation) · [First Launch](https://github.com/AetherraLabs/Aetherra/wiki/First-Launch) |
| Operate and diagnose a session | [Operator Guide](https://github.com/AetherraLabs/Aetherra/wiki/Operator-Guide) · [Runtime UI](https://github.com/AetherraLabs/Aetherra/wiki/Runtime-UI) · [Known Issues](https://github.com/AetherraLabs/Aetherra/wiki/Known-Issues) |
| Understand system responsibilities | [Architecture](https://github.com/AetherraLabs/Aetherra/wiki/Architecture) · [Authority and Ownership](https://github.com/AetherraLabs/Aetherra/wiki/Authority-and-Ownership) · [System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference) |
| Work on the code | [Developer Guide](https://github.com/AetherraLabs/Aetherra/wiki/Developer-Guide) · [Testing and Verification](https://github.com/AetherraLabs/Aetherra/wiki/Testing-and-Verification) · [Contributing](https://github.com/AetherraLabs/Aetherra/wiki/Contributing) |
| Understand continuity and future work | [Memory and Knowledge](https://github.com/AetherraLabs/Aetherra/wiki/Memory-and-Knowledge) · [State Continuity](https://github.com/AetherraLabs/Aetherra/wiki/State-Continuity) · [Development Roadmap](https://github.com/AetherraLabs/Aetherra/wiki/Development-Roadmap) |

## Current checkpoint: November 26, 2026

This rebuild was reconciled against released main [`56623003`](https://github.com/AetherraLabs/Aetherra/commit/56623003675bc99f9e3dfadf15b6254beb183b59), [v0.5.0-beta.22](https://github.com/AetherraLabs/Aetherra/releases/tag/v0.5.0-beta.22).

- **C2b is merged.** Automatic checkpoint selection, atomic durable-head advancement, writer fencing, periodic saving and governed retention use existing Memory, Guardian and Security interfaces.
- **Continuity has bounded verification.** A fresh-process run saved periodic checkpoints, restored the exact durable record before the first Core tick, and supplied a retrieved personal fact to the answering component. The latest run used a deterministic responder; earlier live-model evidence retains its original revision.
- **Temporal integration is separate.** The TemporalConsciousnessEngine component exists; its normal-launch observer remains pending. Recovery-checkpoint retention is not temporal-history retention.
- **Known failures remain visible.** The original checkpoint-delay causes are unresolved, and a pre-existing Homeostasis shutdown defect remains a follow-up. Unattended and production operation remain outside acceptance.

See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for exact revisions, checks, record IDs and limitations. A release version or a subsystem's foundation classification is not a broader readiness decision.

## Explore the knowledge base

[Getting Started](https://github.com/AetherraLabs/Aetherra/wiki/Getting-Started) · [Architecture](https://github.com/AetherraLabs/Aetherra/wiki/Architecture) · [System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference) · [Cognitive Engineering](https://github.com/AetherraLabs/Aetherra/wiki/Cognitive-Engineering) · [Research](https://github.com/AetherraLabs/Aetherra/wiki/Research) · [Project Governance](https://github.com/AetherraLabs/Aetherra/wiki/Project-Governance)

## Official resources

- [Aetherra Labs website](https://aetherra.dev/)
- [Source repository](https://github.com/AetherraLabs/Aetherra)
- [Technical documentation](https://github.com/AetherraLabs/Aetherra/tree/main/docs)
- [Releases](https://github.com/AetherraLabs/Aetherra/releases)
- [Issue tracker](https://github.com/AetherraLabs/Aetherra/issues)

The wiki is a navigation and explanation layer. Source contracts, dated evidence and recorded decisions should be read together; some repository roadmap and readiness prose still describes earlier checkpoints. [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness) explains that distinction.
