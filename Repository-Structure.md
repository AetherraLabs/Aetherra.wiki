# Repository Structure

| Path | Responsibility |
| --- | --- |
| `Aetherra/` | Primary runtime package and systems |
| `Aetherra/consciousness/` | Core observer, checkpoint orchestration and experimental temporal components |
| `Aetherra/aetherra_core/memory/` | Memory implementation and durable checkpoint stream authority |
| `Aetherra/lyrixa/gui/` | React Runtime Observatory and its own Vite build |
| `aetherra_hub/` | Hub services, HTTP blueprints and integration adapters |
| `aetherra_coding/` | Coding and verification utilities |
| `docs/` | Specifications, policies, evidence and runbooks |
| `tests/` | Unit, capability, integration and acceptance checks |
| `tools/`, `scripts/` | Developer and operational utilities |
| `requirements/`, root lockfiles | Dependency inputs and resolved environment graphs |
| `.github/workflows/` | CI, security and release workflows |

The company website lives in `AetherraLabs/Aetherra-Website` and is published at [aetherra.dev](https://aetherra.dev/). The Runtime Observatory and technical documentation remain part of Aetherra; they are not website assets.

Commit reproducible inputs: source, fixtures, lockfiles, configuration templates and reviewed documentation. Keep local databases, audit streams, model caches, environments, dependency trees and build output out of source commits. Sanitized evidence belongs in a deliberate reviewed record or CI artifact.

Begin subsystem work with [System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference), then follow the specification to implementation and tests. A module's presence does not establish normal-launch activation. Pending Temporal integration is separate from the merged Consciousness observer and C2b checkpoint path.

## Source references

- [Repository policy](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/REPOSITORY_STRUCTURE.md)
- [Reviewed source tree](https://github.com/AetherraLabs/Aetherra/tree/56623003675bc99f9e3dfadf15b6254beb183b59)
- [Repository overview](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/README.md)
