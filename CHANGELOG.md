# Changelog

## 1.1.0 — 2026-12-31

- Made the package agent-neutral: installation now covers agents with skill support, agents that read a project instruction file, and any other assistant.
- Moved secret handling and untrusted-content rules into SKILL.md so they always apply.
- Added a default repair limit: stop after two attempts at the same failure without new evidence, unless the user or project sets another limit.
- Added Git and command-discovery checks before the first edit, a delivery format and two worked examples.
- Rewrote the description with the terms users type, and with exclusions.
- Removed engineering-mindset.md, which repeated SKILL.md; its tradeoff procedure is now in decision-governance.md. Removed the duplicate level table from execution-protocol.md.
- Added scenario CM-13 for untrusted repository content and secrets.
- Added the MIT License and a donation section.

Validation: package structure checked. Tested by the maintainer on Codex, including the scenarios in `evaluations/`, where it worked efficiently. The maintainer has used the skill for more than a month, starting with version 1.0.0. No scores are published yet.

## 1.0.0 — 2026-11-27

Initial authored release.

- Engineering mindset and L1–L4 adaptive execution protocol.
- Architecture, implementation, debugging/refactoring, security and performance guidance.
- Explicit scope/decision governance and definition of done.
- Mandatory bounded verification and stop-on-success/blocker rules in SKILL.md.
- Nine on-demand references, twelve behavioral evaluation scenarios and rubric.
- Instruction-only package; no tool permissions, automatic repository modifications or production actions.

Validation: local packaging and static checks are recorded separately from live behavioral evaluation. Live host installation and agent evaluation are not yet verified.
