# Integration Validation

Integration validation checks whether Aetherra's foundations cooperate through their existing contracts. It does not start the full long-running runtime or grant production authority.

From the selected source environment:

```powershell
python -m Aetherra.integration_validation
```

The current validator runs five checks:

| Check | Contract exercised |
| --- | --- |
| Guardian/Security chain | Permitted internal execution and strict denial for an unauthorized caller |
| Homeostasis observation/diagnosis | Health interpretation with actions disabled |
| Maintenance coordination | Cross-system coordination within the governed lifecycle |
| Self-Incorporation scope and rollback | Boundary and refusal behavior without real system-changing application |
| Aether Script runtime gate | Governed script execution contract |

It uses an isolated validation workspace and reports each check's details, overall result and count. Inspect the result and process exit. Missing checks, skipped work or generated sign-off templates do not constitute human acceptance.

The five checks passed on released main `56623003`. The normal-launch 660-second continuity run, full Python suite, GUI tests, release signing and historical live/browser/physical checks are separate evidence; see [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence).

## Authority and limits

Guardian decides; Security enforces. The validator does not own approval, deployment, maintenance mutation or runtime incident closure. Its bounded fixtures are not a proof that every subsystem is healthy in an extended session.

## Source references

- [Validation implementation](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/Aetherra/integration_validation.py)
- [System specification](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_INTEGRATION_VALIDATION.md)
- [Completed merge verification](https://github.com/AetherraLabs/Aetherra/pull/368)

[System Reference](https://github.com/AetherraLabs/Aetherra/wiki/System-Reference) · [Authority and Ownership](https://github.com/AetherraLabs/Aetherra/wiki/Authority-and-Ownership) · [Architecture](https://github.com/AetherraLabs/Aetherra/wiki/Architecture)
