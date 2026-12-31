# Testing and quality gates

Verification exists to establish the intended outcome with sufficient evidence, not to maximize test counts.

## Select checks by risk

| Check | Use when |
|---|---|
| Unit | Isolated logic, invariants, edge conditions. |
| Integration | Real boundaries, schemas, persistence, external interfaces, component interactions. |
| End-to-end | Critical user/system flow or cross-component acceptance. |
| Regression | Existing behavior plausibly affected by the change. |
| Edge cases | Relevant empty/invalid inputs, boundary values, failure paths. |
| Performance | Resource, latency, throughput or scaling requirements or credible regressions. |
| Security | Trust boundaries, permissions, sensitive data or changed attack surface. |
| Recovery | Failure tolerance, migrations, restart, replay or durability requirements. |

Use the project's established tests, static analysis, build and lint tools where relevant. Do not force every check on every task. A smoke check, direct behavioral observation or targeted unit test may suffice for L1; L3/L4 usually require integration evidence and checks tied to system acceptance. A passing mock is not evidence of actual connectivity or deployment.

## Finite verification plan

For the affected scope, identify the criteria, test/observation, expected result and what would justify another pass. For simple work this can be implicit. For complex work record a concise plan and checkpoints. Respect any explicit time, token or retry budget. If none is given, use the default repair limit in SKILL.md.

After a failure, classify it as change-related, pre-existing, environmental or unknown based on evidence. Investigate a credible new hypothesis; rerun only checks invalidated by changes or needed to close a material evidence gap. A repeated failure with no new evidence is a signal to reassess, not to rerun. If no meaningful authorized path remains or the budget is exhausted, stop and report the blocker. If the target suite is flaky, investigate nondeterminism with a bounded, reasoned sample rather than rerunning until green.

Do not weaken assertions, skip failing tests, alter fixtures to mask defects, or report commands not run. Updating a test is legitimate only when an authorized behavior change or demonstrably incorrect test requires it; explain the change. Do not pursue arbitrary coverage targets unless required, and distinguish coverage from correctness.

## Evidence and gates

For each relevant criterion, retain the result and material limits. Evidence may be a test name/command and outcome, observed behavior, benchmark comparison, review finding, or contract check. Do not claim performance improvements without measurements or live integration without relevant evidence. If tooling is unavailable, distinguish static reasoning from runtime verification.

When the implementation meets acceptance and relevant checks pass, perform a bounded final diff review and stop. Unrelated failures or improvements are reported separately; only investigate them if necessary to establish acceptance or separately authorized.
