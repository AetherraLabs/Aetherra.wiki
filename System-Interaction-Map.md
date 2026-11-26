# System Interaction Map

![Conceptual architecture map](https://raw.githubusercontent.com/wiki/AetherraLabs/Aetherra/assets/architecture-map.png)

The following diagrams show responsibility relationships, not an exhaustive call graph or a claim that every optional service runs.

```mermaid
flowchart TD
 U[User] --> L[Lyrixa / interface]
 L --> H[Hub / Chat]
 H --> E[Engine]
 E --> M[Memory]
 E --> AI[Model integration]
 K[Kernel] --> E
 K --> H
 H --> O[Runtime Observatory]
 E --> G[Guardian]
 G --> S[Security]
 S --> A[Governed specialized work]
```

```mermaid
flowchart LR
 H[Homeostasis] --> I[Self-Improvement]
 I --> M[Maintenance coordination]
 M --> G[Guardian review]
 G --> S[Security enforcement]
 S --> X[Self-Incorporation]
 X --> V[Homeostasis verification]
 V --> M
```

The second diagram describes the intended governed lifecycle. Phase B exercises observation and proposals, not approved execution.

[System Index](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/SYSTEM_INDEX.md) · [Maintenance specification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_MAINTENANCE_SYSTEM.md)
