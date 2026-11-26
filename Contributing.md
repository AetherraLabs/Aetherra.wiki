# Contributing

Start with the canonical contributor guide and identify the subsystem that owns the change.

1. Select a bounded problem and record the expected behavior and failure contract.
2. Create an isolated branch from the reviewed source baseline, preserving unrelated work.
3. Reproduce the problem or specify the new contract before implementation.
4. Add focused regression coverage, run appropriate quality and verification gates, and update affected documentation.
5. Open a pull request with the exact source revision, commands/results, retained failures, risks and rollback considerations.

Track unresolved defects and uncertain failures in the [Development Issue Register](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/DEVELOPMENT_ISSUES.md). Link the stable record from the PR; a passing rerun alone does not close an unknown cause.

Dependency, license and release changes have additional checks. Keep the fixed legacy style baseline intact and reject new violations. Do not weaken assertions, timeouts, policy or release signing to obtain a green result.

Aether Script changes require current signatures and strict verification. Do not assume a local hook is installed merely because the contributor guide describes one; verify the actual hook configuration and staged result. The strict repository check is:

```powershell
python tools/verify_aether_scripts.py --root . --strict --profile test --fail-on-any-risk
```

Do not commit credentials, personal memory, raw audit streams, model caches or generated environments. Report vulnerabilities through the [Security Policy](https://github.com/AetherraLabs/Aetherra/wiki/Security-Policy).

Contributions do not expand operating authority by themselves. New capabilities require review of their governance and acceptance boundaries.

## Source references

- [Canonical contributor guide](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/CONTRIBUTING.md)
- [Repository policy](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/REPOSITORY_STRUCTURE.md)
- [Strict script verifier](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/tools/verify_aether_scripts.py)
- [Script-signature workflow](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/.github/workflows/aether-verification.yml)
