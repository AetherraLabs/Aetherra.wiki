# Testing and Verification

Verification is tied to a source revision and an observed result. A unit test, a normal-launch process restart and a live provider turn establish different properties.

| Layer | Evidence sought |
| --- | --- |
| Unit and capability | Inputs, denial, ownership, bounds and failure behavior |
| Integration and boot | Cross-system contracts, routing and required readiness |
| Persistence acceptance | Real storage, retrieval, process restart and exact evidence joins |
| Browser and live provider | Actual client behavior and the configured model producing the reply |
| Shutdown | Receipt acceptance, worker drain, process exit, listener closure and retained errors |
| CI and release | Reviewed source, hosted gates, enforced signing and verified artifacts |

## Latest completed checkpoint

[Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) records the November 26 C2b closeout. The full suite on merge `592c4622` passed **4,158 tests with 38 skipped** and **45.29% coverage**. The 40 GUI tests, build, lint, Python quality and docs checks passed. Released main `56623003` separately passed boot, integration and 660-second functional continuity verification.

All 11 applicable main-push workflows passed. Signing remained enforced, and the released manifest signature and distribution hashes were independently verified. Skips, the advisory HPND validation failure and the existing Homeostasis shutdown defect remain explicit.

## Running checks

Use the [operator runbook](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_OPERATOR_RUNBOOK.md) to provision an isolated supported profile and a credential-free test environment. From that trusted checkout:

```powershell
python tools/alpha_boot_validation.py
python -m Aetherra.integration_validation
python tools/verify_docs_consistency.py
python tools/ci_verify_no_website_artifacts.py
python -m pytest -q --no-showlocals
git diff --check
```

The normal-launch offline continuity check is separate:

```powershell
python tools/alpha_consciousness_smoke.py --continuity --automatic-stream --observe-seconds 660 --output C:\path\to\isolated-evidence
```

Use a fresh output location and the documented environment. Keep private logs and profile databases out of public evidence. Preserve generated reports separately from source changes.

Do not change default collection or coverage while claiming a default-suite result. Record actual exit status, source revision, skips, failures and test doubles. The legacy gate runner accepts the name `memory_core` without implementing that gate; absence is not a pass.

A context-derived deterministic responder is not a live-model pass. Harness SIGINT is not a physical-keyboard check. A zero process exit does not prove every subsystem drained without errors. Passing reruns do not establish an earlier failure's cause.

## References

- [Published verification and CI links, PR #368](https://github.com/AetherraLabs/Aetherra/pull/368)
- [Readiness checklist](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_CHECKLIST.md)
- [Integration validation](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/AETHERRA_INTEGRATION_VALIDATION.md)
- [Development issue practice](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/DEVELOPMENT_ISSUES.md)
