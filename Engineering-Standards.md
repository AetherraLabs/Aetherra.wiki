# Engineering Standards

Aetherra's Understanding Rule is a completion gate: explain the system's actual purpose, why it exists, what authority it owns and does not own, how it fails, and how it interacts with other systems. Code volume and test counts cannot replace that understanding.

## Review expectations

- Preserve ownership: Guardian decides, Security enforces, Self-Improvement proposes, Self-Incorporation applies approved changes, Homeostasis observes and verifies, and Maintenance coordinates.
- Define failure and recovery contracts before changing persistence or lifecycle behavior.
- Test denial, malformed state, uncertainty, cancellation, competing ownership and process restart alongside success.
- Record unknowns rather than inventing success, readiness or causation.
- Keep the existing fixed quality baseline and signing controls intact.
- Update the specification and source-bound evidence when behavior changes.

## Development issues and evidence

The [Development Issue Register](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/DEVELOPMENT_ISSUES.md) is a standing practice across Aetherra, not a temporary alpha checklist. Preserve initial failures, distinguish proven findings from hypotheses, assign a concrete next action, and retain explicit closure criteria. Passing reruns and improved diagnostics do not resolve an unknown cause.

Development issues concern engineering defects across revisions. Future runtime incidents should be separate records for individual occurrences. Neither record grants runtime authority or implicitly accepts a risk.

A reviewable change identifies its source revision, affected contracts, expected behavior, commands, observed outcomes and remaining limits. A proposed improvement is not an approved action; a passing local test is not hosted CI; a signed release is not a production-readiness decision. See [Verification Evidence](https://github.com/AetherraLabs/Aetherra/wiki/Verification-Evidence) for a concrete example of keeping these boundaries separate.

## Source references

- [Understanding Rule](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/UNDERSTANDING_RULE.md)
- [Development issue practice](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/docs/DEVELOPMENT_ISSUES.md)
- [Canonical contributor guide](https://github.com/AetherraLabs/Aetherra/blob/56623003675bc99f9e3dfadf15b6254beb183b59/CONTRIBUTING.md)
