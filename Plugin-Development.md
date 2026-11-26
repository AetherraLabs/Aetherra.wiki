# Plugin Development

Plugins extend Aetherra with specialized capabilities; they are not independent governance authorities. A plugin's presence, registration or successful import does not establish that it is safe to execute.

## Proposed contributor workflow

1. Define the plugin's purpose, inputs, outputs, dependencies and requested capabilities.
2. Identify filesystem, network, execution and persistence boundaries. Route privileged operations through the existing Guardian and Security contracts.
3. Keep initialization bounded and handle missing dependencies without falsely reporting readiness.
4. Test permitted and denied operations, malformed input, cancellation, failure cleanup and any rollback behavior.
5. Submit the implementation and evidence for review before enabling it in an accepted runtime profile.

Avoid broad capability grants, unreviewed dependency additions, direct modification of another subsystem's storage and background workers without lifecycle ownership. Optional plugin dependency graphs require their own verification; the desktop alpha lock does not certify them.

For script-based workflows, consult [Aether Script](https://github.com/AetherraLabs/Aetherra/wiki/Aether-Script). For approved system integration, consult [Self-Incorporation](https://github.com/AetherraLabs/Aetherra/wiki/Self-Incorporation). This page describes a recommended workflow, not a verified plugin SDK tutorial.

## Authoritative references

- [Security system](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_SECURITY_SYSTEM.md)
- [Self-Incorporation](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_SELF-INCORPORATION_SYSTEM.md)
- [Installation scope](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/DESKTOP_INSTALLATION.md)
