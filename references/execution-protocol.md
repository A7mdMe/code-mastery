# Execution protocol

## Start from the task type

- New implementation: read the relevant specification, define observable outcomes and dependencies, then build.
- Existing system change: inspect affected contracts, implementation and tests; preserve existing behavior outside the requested delta.
- Diagnosis: reproduce or gather evidence before proposing changes. If asked for diagnosis only, do not edit.
- Review: report actionable findings with location, severity, impact and evidence. Do not implement unless requested.

## Keep a working record

Execution levels are defined in SKILL.md. For L3/L4, maintain a concise working record of current milestone, criteria, evidence, blockers and consequential decisions. Reuse existing project tracking rather than generating parallel documentation. Resume from the recorded state after interruption; do not repeat completed work without a reason.

## New systems and major redesigns

1. Establish scope, system boundaries, constraints, approved architecture and nonfunctional requirements. Do not replace the owner's architecture with your own.
2. Identify sources of truth, components, ownership and dependency ordering. Define important interfaces and data semantics before their implementations; resolve conflicting contracts before integration.
3. Determine resource and operational assumptions, failure domains and recovery requirements. Make these explicit where relevant, not mandatory infrastructure for every project.
4. Implement dependency-ordered vertical slices or components with observable outcomes. Verify each milestone independently, then verify its actual integration. A mock-only milestone does not prove live integration.
5. Check complete user/system flows, data integrity, failure behavior and deployment readiness as required by the specification. Do not deploy merely because a stage is ready.

## Handling uncertainty

Resolve routine, low-risk implementation ambiguity using established conventions and disclose meaningful assumptions. Ask a targeted question for conflicting requirements or irreversible choices. Continue independent authorized work where practical. Do not reinterpret missing requirements as permission to add features.

## Completion discipline

Define success at the start; refine only when evidence reveals an actual missing criterion or the user changes the requirements. Do not move the goalposts in pursuit of perfection. Use SKILL.md bounded verification and stop rules for every stage and for the overall task.
