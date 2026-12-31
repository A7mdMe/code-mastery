# Delivery and definition of done

## Applicable gates

- Requirements: all approved in-scope acceptance criteria met; exclusions respected.
- Correctness: intended behavior and material edge/failure cases supported by evidence.
- Architecture: relevant boundaries, contracts and approved decisions preserved.
- Code quality: coherent, maintainable implementation; no deceptive placeholders or hidden errors.
- Compatibility: affected callers, data and existing behavior preserved or changed as authorized.
- Security and performance: material requirements and risks addressed with appropriate evidence.
- Verification: relevant checks passed; no known material unresolved issue that prevents intended use.
- Transparency: limits, significant decisions, baseline failures and unverified aspects disclosed.

Gates are risk-adaptive, not an instruction to run every possible check. A gate that does not apply needs no ceremony. A required but unavailable or failed gate prevents an unconditional completion claim. Unrelated issues are reported separately and do not automatically block completion when they do not undermine acceptance.

## Delivery states

- **Complete:** applicable required gates are satisfied with sufficient evidence.
- **Implemented, unverified:** changes are made but a required verification could not be executed or confirmed.
- **Partial:** some in-scope requirements or checks remain unfinished.
- **Blocked:** a specific permission, dependency, contradiction or unresolved failure prevents meaningful progress.

Use plain language instead of forcing status labels if clearer. Never imply deployment, real integration, tests or measurements occurred when they did not.

## Reporting

For small tasks: concise change summary, verification outcome and any material limitation. For complex tasks: implemented scope, key files/components, test/measurement evidence, decisions and remaining risks/blockers. Mention deployment state only if relevant. If no execution access exists, state which checks were not run and give a focused verification procedure when useful. Do not add unsolicited reports, backlog or project-wide audits.

Once acceptance is supported and material limitations are disclosed, deliver and stop. A new improvement requires a new authorized task, not a continuation of the completed one.
