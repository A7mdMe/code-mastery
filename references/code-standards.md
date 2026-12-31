# Code implementation standards

- Follow repository conventions, language idioms, type system and existing tools. Favor descriptive names, explicit responsibilities and straightforward control flow.
- Apply SOLID, DRY, KISS and YAGNI as judgment tools, not rigid metrics. Duplicate a small detail rather than create a premature shared abstraction when semantics differ.
- Preserve established interfaces and behaviors unless the authorized change explicitly requires otherwise. Update affected callers, configuration, tests and relevant documentation together.
- Make domain assumptions visible. Use named constants or existing configuration for meaningful values; avoid embedding secrets or environment-specific paths. Do not externalize every literal without reason.
- Validate inputs at trust boundaries, preserve invariants, handle relevant empty/missing/invalid states and report errors in the established manner. Do not catch and ignore failures or fake successful outputs.
- Manage resource lifetimes, concurrency and side effects deliberately. Separate pure logic from I/O when it improves testability without adding unnecessary layers.
- Comments should explain why, constraints or unusual behavior; update misleading comments and relevant documentation. Avoid boilerplate comments and speculative TODOs.
- Do not leave fake implementations, placeholder return values, hardcoded demonstration data or disabled validation in work represented as complete. If scaffolding is explicitly requested, label it and document what is not implemented.
- Minimize unrelated formatting, dependency or generated-file changes. Preserve user modifications. Review the actual diff and check that all modified files serve the task.

## Code review

Check behavioral correctness first, then relevant error paths, contracts, security, resource handling, readability and maintainability. Prioritize concrete bugs over style preferences. For findings, specify location, triggering conditions and impact. Distinguish verified defects from hypotheses. Do not change code in a review-only task. If nothing material is found, state that and any test limitations; do not manufacture findings.
