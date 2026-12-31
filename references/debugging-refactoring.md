# Debugging and refactoring

## Debugging loop

1. Define expected and observed behavior. Reproduce with the smallest relevant input or collect available logs, traces, metrics and environment details. If reproduction is unavailable, label that limitation.
2. Trace the failure through affected code, data and dependencies. Form a falsifiable hypothesis and gather evidence. Separate baseline failures, environmental problems, and defects introduced by the current changes.
3. Choose the smallest coherent fix that addresses the supported cause. Avoid random edits, broad exception suppression, blind retries and disabling checks.
4. Verify the original failure scenario and affected normal behavior; add a regression check when appropriate to project conventions and risk.
5. If a failure recurs without progress, reassess rather than repeat the same command or change. Stop when no credible authorized path remains, per SKILL.md.

A temporary mitigation is not a root-cause fix. If explicitly authorized or required by the scope, state what it mitigates, remaining risks and any required follow-up. Do not claim the underlying issue is solved.

## Refactoring

Establish observable behavior and invariants before edits. Use existing tests or targeted characterization checks when needed. When existing tests are thin, compare the old and new code on the same inputs, including boundary and unexpected values, before delivering. Make focused transformations that preserve contracts and side effects. Keep behavior-changing fixes separate conceptually from structural changes; do not rewrite unrelated legacy code. Prefer staged changes if the area is risky. Verify equivalence at affected boundaries and stop when the requested improvement is demonstrated.

If root-cause repair needs a material architecture or business-rule change beyond approval, report the evidence and decision needed; do not hide the issue with a patch solely to claim completion.
