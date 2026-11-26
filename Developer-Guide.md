# Developer Guide

![Aetherra — Developer Guide](https://raw.githubusercontent.com/wiki/AetherraLabs/Aetherra/assets/developer-guide.png)


This guide introduces the engineering workflow for contributors to Aetherra. The repository, rather than this Wiki, defines executable contracts and current acceptance criteria.

| Resource | Purpose |
|---|---|
| [Repository Structure](https://github.com/AetherraLabs/Aetherra/wiki/Repository-Structure) | Locate source, tests and reproducible inputs. |
| [API Reference](https://github.com/AetherraLabs/Aetherra/wiki/API-Reference) | Understand Hub interfaces and status semantics. |
| [Plugin Development](https://github.com/AetherraLabs/Aetherra/wiki/Plugin-Development) | Extend the system without bypassing governance. |
| [Engineering Standards](https://github.com/AetherraLabs/Aetherra/wiki/Engineering-Standards) | Preserve ownership, failure handling and review discipline. |
| [Testing and Verification](https://github.com/AetherraLabs/Aetherra/wiki/Testing-and-Verification) | Establish evidence for changes. |
| [Contributing](https://github.com/AetherraLabs/Aetherra/wiki/Contributing) | Prepare a reviewable contribution. |

Start from an isolated checkout and the supported [installation](https://github.com/AetherraLabs/Aetherra/wiki/Installation). Identify the subsystem that owns the proposed change, read its specification and existing tests, and document the expected failure behavior before implementation. Do not use a running personal profile as a test fixture. Keep credentials and generated state outside source control. Consult [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for the reviewed source and distinguish historical specifications from current implementation and test evidence.

## Authoritative references

- [Contributor guide](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/CONTRIBUTING.md)
- [Understanding Rule](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/UNDERSTANDING_RULE.md)
