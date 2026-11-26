# Troubleshooting

Preserve evidence before changing configuration. Use a disposable profile, and keep governance and signing enforced.

| Symptom | First investigation |
| --- | --- |
| Dependency conflict | Confirm the supported Python version and exact desktop lock; run `python -m pip check` and the lock-sync check. |
| Retrieval model unavailable | Check the provisioned model revision and absolute `HF_HOME` cache path. Offline operation still needs the downloaded model. |
| Hub unavailable | Confirm the requested listener belongs to this launcher and inspect startup and JSON readiness separately. |
| HTTP 200 with HTML | Check the route; the SPA fallback is not an API health response. Use documented JSON endpoints. |
| Authentication failure | Check the appropriate chat/control token configuration and request header without printing the token. |
| Chat fallback | Check provider availability and policy. Fallback output does not establish live generation. |
| Observer disabled or offline | Confirm the explicit opt-in and effective policy. Disabled may be intentional. |
| Missing/corrupt checkpoint | Preserve the exact stream and profile identity; do not replace failed restoration with guessed state. |
| Lost writer ownership | Another acquisition may have fenced this runtime. Do not treat persistence as healthy or automatically reacquire. |
| Retention approval required | Inspect the approved operation and denial/approval evidence; do not widen permissions to make pruning pass. |
| Uncertain save or shutdown | Keep the committed/acknowledged distinction, operation IDs and bounded-drain evidence. Do not assume success or automatically retry writes. |
| Watchdog “Event loop stopped before Future completed” | Known pre-existing Homeostasis teardown defect; record the error and actual process/receipt outcome separately. |

The compatibility server can return `503 hub_busy` with `Retry-After: 1`. This is not a guarantee that replaying a mutation is safe. A client timeout also does not establish that a turn or checkpoint was never committed.

Collect the revision, sanitized error code, monotonic timing, ownership state, actual exit status and relevant opaque IDs. Never publish credentials, raw private conversation content or private filesystem paths. Track unresolved causes through [Known Issues](https://github.com/AetherraLabs/Aetherra/wiki/Known-Issues) and the development register.

## Source references

- [Operator runbook](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/ALPHA_OPERATOR_RUNBOOK.md)
- [Installation guide](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/DESKTOP_INSTALLATION.md)
- [Development issue register](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/DEVELOPMENT_ISSUES.md)
- [Recorded shutdown diagnostic and bounded results](https://github.com/AetherraLabs/Aetherra/pull/368)
