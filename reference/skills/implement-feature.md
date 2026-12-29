# Feature Implementation Playbook

1. Read the project instructions and relevant central core/profile standards.
2. Inspect the existing implementation and tests before proposing changes.
3. Clarify expected behaviour, acceptance criteria and non-goals. Ask only for essential missing information.
4. Trace affected UI, API, domain, persistence, permissions and integrations.
5. Identify contracts and invariants that must not change.
6. Write a concise implementation plan for non-trivial work.
7. Implement the smallest coherent change following existing conventions.
8. Add or update tests for normal, boundary, invalid and failure paths.
9. Consider security, privacy, accessibility, observability, concurrency and migration impact where relevant.
10. Run focused tests, then relevant regression checks.
11. Read `reference/skills/independent-review.md` for meaningful or high-risk changes.
12. Report changes, checks, results and residual risks honestly.

Do not fabricate requirements, API responses, test results or successful external operations. Do not introduce a new framework or dependency without a reason.
