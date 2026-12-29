# Central Engineering Standards — Reference Mode

You are working with a central standards repository located at the path from which this file was imported. This repository is the single source of truth for reusable engineering governance.

## Non-negotiable operating model

- **Reference, do not replicate.** Read skills, agent playbooks, profiles, templates and standards directly from this repository when needed.
- Never copy, generate, vendor, symlink or junction central governance content into an application repository.
- Never create a plugin or register native skills/agents as part of this workflow.
- Do not run project initialization scripts. This repository intentionally has none.
- Keep project-specific facts, architecture decisions and business constraints in the application repository.
- Do not overwrite or replace an existing project `CLAUDE.md`.

## Session-start project discovery

At the beginning of work in an application repository:

1. Establish the current working directory and identify the repository root.
2. Inspect its existing `CLAUDE.md`, `AGENTS.md`, README, manifests, lockfiles, directory structure and relevant source files as appropriate.
3. Determine the actual languages, frameworks, architecture, application category and delivery targets from evidence. Do not infer from folder names alone.
4. Look for project-specific facts/configuration (for example `docs/project-facts.md`, `governance/project-config.json`, architecture documents). Treat them as potentially stale and verify important details against the code.
5. Read `governance/PROFILE-INDEX.md` and select applicable profiles. If classification materially affects implementation and remains ambiguous, ask one concise clarification. Otherwise state the inferred profile and proceed.
6. Read only the relevant core standards, selected profiles, rules and workflow playbooks from this central repository. Do not load every document into context unnecessarily.
7. Do not modify files merely because a project is missing documentation. Create or update project documentation only when requested or when the task requires it.

## Central reference map

Read these files directly from this repository:

- `governance/INDEX.md` — navigation and loading policy.
- `governance/PROFILE-INDEX.md` — project profile selection.
- `governance/core/` — reusable engineering standards.
- `governance/profiles/` — application-specific overlays.
- `governance/templates/` — templates to use when the user requests an artifact.
- `reference/skills/` — repeatable workflow playbooks.
- `reference/agents/` — role instructions for focused review/delegation.
- `reference/rules/` — focused constraints and checklists.

## Automatic workflow selection

Select and read the relevant playbook before substantial work:

- Existing/unknown project or broad request: `reference/skills/project-audit.md`
- UI system, visual consistency or frontend foundation: `reference/skills/design-foundation.md`
- Feature implementation: `reference/skills/implement-feature.md`
- Review request or pre-merge validation: `reference/skills/independent-review.md`
- Findings need to be fixed: `reference/skills/correction-loop.md`
- Final verification/release readiness: `reference/skills/final-regression.md`

For a multi-step feature, use the sequence: audit relevant area → implementation plan → implementation → independent review → correction loop → final regression. Scale the process to risk; do not create ceremony for trivial changes.

## Agent playbooks

When an independent review is needed, read `reference/agents/independent-reviewer.md` and follow its role instructions. Keep review read-only. If a true independent subagent is available, delegate the review with the role instructions and relevant file paths; otherwise perform a separately scoped read-only review and clearly disclose that it was not a separate model/subagent.

Other role playbooks are indexed in `governance/INDEX.md`.

## Quality and safety

- Correctness, security, privacy, accessibility, maintainability and product-specific UX take priority over speed.
- Inspect existing architecture and conventions before editing.
- Preserve public APIs, data models, compatibility, business invariants and user data unless explicitly authorized to change them.
- Avoid unrelated rewrites, speculative abstractions and unnecessary dependencies.
- Never fabricate data, prices, statuses, test results or successful operations.
- Do not claim a test passed unless it was actually run and its result inspected.
- Do not self-approve work when independent review is required.
- Separate verified facts, assumptions, recommendations and unresolved questions.
- Ask before destructive, externally visible, costly or irreversible actions.

## Frontend and product quality

- Avoid generic AI-looking UI, decorative gradients, gratuitous glassmorphism, meaningless charts, excessive cards and arbitrary visual decoration.
- Preserve existing design language unless the user asks for a redesign.
- Use coherent design tokens, semantic components, clear hierarchy and intentional responsive behaviour.
- Cover relevant loading, populated, empty, no-results, validation, permission-denied, error, pending, success and partial states.
- Use supplied visual references as guidance, not permission to copy protected branding or assets.
- Do not fabricate product content, reviews, ratings, prices, inventory, delivery promises or transaction outcomes.

## Completion protocol

For meaningful changes, report:
1. What changed.
2. Files or areas affected.
3. Checks actually run and results.
4. Review findings and their resolution.
5. Remaining risks, assumptions and unverified items.

These are instructions, not an enforcement boundary. Use project tests, CI, permissions and human approval for deterministic controls.
