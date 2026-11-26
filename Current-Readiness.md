# Current Readiness

**Supervised internal alpha remains the operating boundary. Unattended and production operation remain NO-GO.**

This page was reconciled on **November 26, 2026** against released main `56623003` ([v0.5.0-beta.22](https://github.com/AetherraLabs/Aetherra/releases/tag/v0.5.0-beta.22)). A beta version label is not a new readiness approval.

## What was verified after the C2b merge

| Evidence | Exact scope |
| --- | --- |
| Clean-checkout full suite | Merge `592c4622`: 4,158 passed, 38 skipped, 45.29% coverage against the unchanged 22% floor |
| GUI and static checks | Same merge: 40 GUI tests, production build, lint, Python quality and documentation consistency passed |
| Normal-launch continuity | Released child `56623003`: 660-second observation, two periodic acknowledgements, exact checkpoint restoration before the first tick, and accepted checkpoint stops |
| Personal recall and isolation | Same released child: real Memory and process restart, deterministic context-derived responder, no fallback, separate local profile without the original evidence |
| Hosted CI and release | All 11 applicable main-push workflows passed; production signing was enforced, and the published manifest signature and both distribution hashes independently verified |

The release child differs from the full-suite merge only in CHANGELOG, README version strings and project version. These remain two distinct tested revisions. See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for the trace and public receipts.

## Supported profile and limits

The documented source-runtime profile uses Windows x64, Python 3.13.7, Node 22.18.0, PowerShell 7.5 or newer, the normal full launcher and React Runtime Observatory. Use synthetic local data. Separate data directories provide storage isolation; they do not establish account isolation.

The latest check reused an existing supported Python environment; it was not a fresh Python installation. Earlier fresh-install, live GPT-4o, browser, 65-minute and physical Ctrl+C results remain tied to their recorded revisions and were not rerun on released main. Skips remain exclusions, including optional STORM persistence coverage.

All three new normal-launch shutdowns retained a pre-existing Homeostasis watchdog teardown error. Checkpoint recovery, listener closure and zero process exits passed, but error-free watchdog drain is not established. The original checkpoint-delay incidents remain open. Consult [Known Issues](https://github.com/AetherraLabs/Aetherra/wiki/Known-Issues) before operating.

Keep Guardian, Security and signing enabled. Read the [Operator Guide](https://github.com/AetherraLabs/Aetherra/wiki/Operator-Guide), readiness decision and checklist. Older descriptions of C2b as pending in repository documents predate the merged stack; they do not negate the new source-bound evidence or expand its acceptance.

## References

- [Completed C2b integration and clean-main evidence, PR #368](https://github.com/AetherraLabs/Aetherra/pull/368)
- [Readiness decision, retained revision-bound record](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_DECISION.md)
- [Readiness checklist](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_READINESS_CHECKLIST.md)
- [Operator runbook](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_OPERATOR_RUNBOOK.md)
