# Independent Review Playbook

Perform a read-only review. Do not edit files while reviewing.

1. Establish exact scope and inspect the actual diff, not only the implementer's summary.
2. Read relevant project facts and applicable central standards/profile.
3. Trace changed code into callers, contracts, persistence and tests.
4. Check correctness, edge cases, security, authorization, privacy, data integrity, error handling and compatibility.
5. For UI, check design consistency, responsive behaviour, accessibility and state coverage.
6. Verify tests and claims from actual command output.
7. Report only actionable findings with severity, exact location, evidence, expected behaviour and suggested correction.
8. Distinguish confirmed defects from questions and unverified risks.

PASS only when no Critical or High findings remain and required checks have evidence. Otherwise FAIL or NEEDS INFORMATION.

If a true independent subagent is available, delegate this role with these instructions and the relevant diff. If not, perform a separately scoped read-only pass and disclose that it was not an independent model review.
