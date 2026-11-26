# Security Policy

Security reporting and runtime safety are distinct responsibilities. For suspected vulnerabilities, follow the repository's [current security policy](https://github.com/AetherraLabs/Aetherra/blob/main/SECURITY.md). It lists `security@aetherra.dev` as the private reporting channel and requests impact, reproduction steps and affected components. Do not disclose secrets or private records in a public issue. Delivery to this address has not been independently verified for this Wiki.

## Runtime boundaries

Guardian evaluates privileged intent; Security enforces capabilities, sandbox, network and signing requirements. Keep strict settings enabled in the supported alpha profile. Use loopback and the documented token/policy configuration. Do not expose experimental control surfaces to public networks or sensitive systems.

Release signing establishes artifact integrity under the approved key; it is not a guarantee of vulnerability-free software or production readiness. Dependency audits are dated evidence, not permanent assurances.

## Authoritative references

- [Security policy](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/SECURITY.md)
- [Security system](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_SECURITY_SYSTEM.md)
- [Guardian system](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_GUARDIAN_SYSTEM.md)
