# Verification Evidence

**Snapshot: November 26, 2026.** This page summarizes completed evidence from the C2b stack and DEV-CKPT-001 follow-up. It does not broaden acceptance beyond supervised internal alpha or turn an unresolved incident into a closed issue.

## Source revisions

| Revision | Role |
| --- | --- |
| [`592c4622`](https://github.com/AetherraLabs/Aetherra/commit/592c462244252abe5626b825e642f3977f84a431) | Final main merge of [PR #368](https://github.com/AetherraLabs/Aetherra/pull/368); full-suite and main-push CI source. |
| [`56623003`](https://github.com/AetherraLabs/Aetherra/commit/56623003675bc99f9e3dfadf15b6254beb183b59) | Direct release child, published as [v0.5.0-beta.22](https://github.com/AetherraLabs/Aetherra/releases/tag/v0.5.0-beta.22); clean-checkout boot and runtime source. Only CHANGELOG, README version strings and project.version differ from the tested merge. |
| [`4d9c8f8e`](https://github.com/AetherraLabs/Aetherra/commit/4d9c8f8e455b87624e6918dbcc784577950af4fb) | Earlier product revision with 65-minute, live GPT-4o, browser and physical-keyboard observations. Those results are historical, not executions of the merged source. |

The twelve PRs merged in dependency order: #356–#360 and #362–#368. Review corrected active containment checks, concurrent one-use approval consumption and STOPPING status publication before landing. #362 replaced the closed #361 slice. The [public integration and verification record](https://github.com/AetherraLabs/Aetherra/pull/368) records the final diffs, corrections and CI provenance.

## Completed checks

| Check | Source | Observed result |
| --- | --- | --- |
| Full configured Python suite | `592c4622` | **4,158 passed, 38 skipped**, process exit 0; **45.29%** coverage against the unchanged **22%** floor. |
| Python quality and documentation consistency | `592c4622` | Zero new or edited style violations across 1,446 sources; zero missing documented environment variables/endpoints. The legacy style baseline remains. |
| GUI dependencies, tests, build and lint | `592c4622` | Fresh offline dependency installation; **40 tests passed**; build and lint passed. Existing large-chunk warning remains. |
| Final PR CI | Head `6351046e`, tested merge tree equal to `592c4622` | 37 checks succeeded, one expected Dependabot skip; [Quality Gates](https://github.com/AetherraLabs/Aetherra/actions/runs/45779440866). |
| Main-push CI | `592c4622` | All **11 applicable workflows / 24 jobs** passed, including production bundle signing and signed-manifest enforcement; [main Quality Gates](https://github.com/AetherraLabs/Aetherra/actions/runs/45781733712). |
| Boot and integration validation | `56623003` | Four boot checks and five integration checks passed. |
| Implemented direct gates | `56623003` | Launcher smoke and strict-security checks passed. The legacy `memory_core` gate name has no implementation and did not run. An HTTP 200 probe is informational, not proof of outbound denial. |
| Normal-launch continuity | `56623003` | 660-second observation, default 300-second save interval, retention setting 10; two periodic acknowledgements, exact restart restoration and local-profile isolation. |
| Release verification | beta.22 | [Release workflow](https://github.com/AetherraLabs/Aetherra/actions/runs/45783618811) passed. Independent downloads verified the Ed25519 manifest signature, both signed distribution hashes and all five asset digests against GitHub metadata. Signing controls and the trusted public key were unchanged. |

Full-suite skips cover unavailable optional components, platform-specific cases and disabled or placeholder tests. One optional STORM persistence case was skipped with a persistence diagnostic; it is not a passing persistence test. The clean Python checkouts reused the supported installed environment; only the GUI dependency installation was freshly performed in this verification.

## Checkpoint trace across restart

The normal launcher ran three actual processes with real Memory, Guardian and Security and isolated local data directories. Text generation used the offline `deterministic/context-responder` double.

1. Two periodic records, `d6dd0ffdad284e20a07dfb2284399cbf` and `ceda7bee80fe413b89a6fedd8bfbdc8d`, were acknowledged within the observation window and their one-second attempt budgets.
2. The first orderly stop acknowledged generation 3, Memory record **`30f17a4b8a994eb69b3fd61a8b9679cf`**, under writer epoch 1.
3. A new process restored that exact durable head under **epoch 2 before its first Core tick**. Stored, restored and pre-first-tick aggregate state matched.
4. The second stop acknowledged generation 4, record `91f337bd8e244ed2beb597a35825098a`.

A retained setting of 10 was used, but four committed checkpoints do not demonstrate pruning at ten. Signed audit verification passed. The two stop receipts were acknowledged; all three processes exited zero, closed their listeners and required no cleanup kill. They used harness SIGINT, not a physical keyboard.

## Personal-memory trace

Synthetic personal record **`ebeeeb2dc4bbf6606956744f87a7d805`** was written, retrieved after process restart with empty chat history, and supplied with its stored structured content to the actual responder. `fallback=false` was verified. Missing information was acknowledged.

The separate local profile contained neither the original fact nor its checkpoint head. It returned no original retrieved IDs and remained blocked/missing before observer ticks. This demonstrates **storage isolation by local data directory**, not account isolation. Checkpoint and synthetic Temporal-history records were excluded from chat context; the history record remained stored.

## What remains unresolved

- **Homeostasis shutdown:** all three normal shutdowns logged `Fatal watchdog thread error: Event loop stopped before Future completed`. Unchanged code and historical logs establish this as a pre-existing lifecycle defect. Checkpoint success and zero exits do not prove that every watchdog operation drained.
- **ALPHA-CKPT-001 and DEV-CKPT-001:** the original runtime delays and their full causal chains remain unexplained. Passing reruns do not close them.
- **Advisory license validation:** the unchanged HPND override validator still reports a failure; separate enforced license and signing checks pass. A green advisory step is not a successful validation.
- **Fresh end-to-end scope:** no new live-model, browser, physical-keyboard or 65-minute endurance result was obtained on this merged main.

Earlier live GPT-4o turns (zero fallback), browser reconnect, two physical Ctrl+C checks and extended observation retain their original source bindings in the [historical delivery receipt](https://github.com/AetherraLabs/Aetherra/blob/7e230a44d5c7bbad85f79f58845091491bab1e3d/docs/evidence/dev_ckpt_001_delivery_2026-11-25.json) and [PR #368](https://github.com/AetherraLabs/Aetherra/pull/368). Earlier failures remain part of that record.

## Reading the evidence

Public PR and CI records support this summary; private runtime artifacts and conversations are not copied into the wiki. Repository readiness documents retain their historical decisions. This dated reconciliation records newer bounded checks without rewriting those decisions. Continue with [Current Readiness](https://github.com/AetherraLabs/Aetherra/wiki/Current-Readiness), [Known Issues](https://github.com/AetherraLabs/Aetherra/wiki/Known-Issues) and [Development Roadmap](https://github.com/AetherraLabs/Aetherra/wiki/Development-Roadmap).
