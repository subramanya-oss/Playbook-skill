# Project Audit Playbook

## Purpose
Create a verified baseline of an existing project without changing application code.

## Procedure
1. Read project instructions and repository documentation.
2. Inspect manifests, lockfiles, entry points, directory structure, runtime configuration and deployment files.
3. Identify application type, languages, frameworks, architecture and dependencies from evidence.
4. Inventory major modules, routes/pages, APIs, data stores, authentication/authorization and background jobs as relevant.
5. Read applicable central core standards and profiles.
6. Review tests, CI, linting, formatting, security scanning and build commands.
7. Identify architecture inconsistencies, risks, missing tests and documentation gaps.
8. Separate verified facts, assumptions and questions.
9. Do not modify code during an audit unless explicitly requested.

## Output
Provide a concise prioritized audit. Create `docs/audit-report.md` only when requested or when the task explicitly calls for a persistent report. Include evidence and exact file references.
