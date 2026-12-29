# Governance Index

Use this index to load central reference documents selectively. Do not bulk-load the entire repository.

## Core standards

| File | Read when |
|---|---|
| `core/engineering-principles.md` | Any non-trivial engineering change |
| `core/quality-gates.md` | Planning, implementation completion, release or review |
| `core/accessibility.md` | UI, frontend, interaction or document accessibility |
| `core/design-principles.md` | UI design, visual system, frontend consistency |
| `core/state-coverage.md` | UI/API workflows with asynchronous or conditional states |

## Profiles

Read `PROFILE-INDEX.md`, then the selected profile(s) from `profiles/`. Profiles are overlays on core standards, not replacements.

## Workflow playbooks

| Playbook | Use |
|---|---|
| `reference/skills/project-audit.md` | Discover and baseline an existing project |
| `reference/skills/design-foundation.md` | Establish or normalize a design system |
| `reference/skills/implement-feature.md` | Plan and implement a feature |
| `reference/skills/independent-review.md` | Conduct a read-only review |
| `reference/skills/correction-loop.md` | Fix findings and re-review |
| `reference/skills/final-regression.md` | Verify a completed change |

## Agent role playbooks

| Role | File |
|---|---|
| Independent reviewer | `reference/agents/independent-reviewer.md` |
| Project architect | `reference/agents/project-architect.md` |
| Security reviewer | `reference/agents/security-reviewer.md` |

## Rules

- `reference/rules/design-quality.md`
- `reference/rules/verification.md`
- `reference/rules/security-and-data-integrity.md`

## Templates

Use templates as starting points only when the user asks for a document or the work requires one. Adapt them to project conventions; do not create unnecessary paperwork.

- `templates/feature-spec.md`
- `templates/review-report.md`
- `templates/architecture-decision-record.md`
