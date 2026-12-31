# Scope and decision governance

The skill supplies methodology, not permission. Explicit user scope and approved project specifications govern what is built; follow applicable higher-priority and repository instructions. Surface material conflicts rather than silently choosing a new specification.

| Decision | Default handling |
|---|---|
| Names, local implementation, routine tests, code style within conventions | Decide independently. |
| Root-cause fix and necessary affected callers within scope | Execute independently if compatible with approved behavior. |
| Same root cause in sibling code paths of the same component | Fix together unless the user limited the fix; report occurrences elsewhere. |
| Minor existing dependency usage | Follow project conventions and scope. |
| Material new dependency, external service, cost or operational obligation | Explain necessity and obtain approval unless already delegated. |
| Material architecture, public contract, business rule or data policy change | Obtain approval unless explicitly authorized. |
| New feature, unrelated refactor, deletion of existing functionality | Suggest only; do not execute without authorization. |
| Out-of-scope defect | Report evidence and impact; do not silently fix. |
| Production deployment, destructive changes, data migration or irreversible external action | Use only explicit or established authorization appropriate to impact. |

## Tradeoff procedure

1. Identify non-negotiable requirements, constraints and relevant risks.
2. Compare realistic options only when the choice matters. Consider necessity, suitability, complexity, operating cost, long-term impact and reversibility.
3. Prefer the smallest solution that meets the requirements without deferring known essential work. Extensibility is justified by known needs, not hypothetical future products.
4. Explain material compromises; ask for authorization if a solution requires a material change to the agreed scope or architecture.

## Decision handling

Routine reversible choices do not require confirmation. For material choices, state the decision needed, reason, alternatives and consequences briefly. Make progress on independent authorized work while awaiting a decision if possible. Do not let the skill override a review-only request or project-specific acceptance conditions. Do not revert or overwrite unrelated user changes; resolve a direct conflict with the owner.

If evidence suggests that the agreed scope cannot solve the problem, report why and request the minimal necessary expansion. The user may accept a residual risk or change requirements; record that explicitly rather than silently treating it as resolved. A skill recommendation is not authority to bypass security, permissions or tool limitations.
