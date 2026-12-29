# Quality Gates

Scale gates to change risk. For meaningful production changes, consider:

- Requirements: expected behaviour, edge cases, acceptance criteria and non-goals are clear.
- Architecture: change fits existing boundaries and records material decisions.
- Correctness: normal, boundary, invalid and failure paths are covered.
- Security: authentication, authorization, input validation, secrets and data exposure are reviewed.
- Reliability: timeouts, retries, idempotency, cancellation and partial failures are considered where applicable.
- Data: migrations, consistency, backward compatibility, retention and recovery are considered.
- UX/accessibility: applicable interaction states, keyboard use, semantics and responsive behaviour are checked.
- Tests: focused tests and relevant regression suite are run.
- Operations: logs, metrics, tracing, configuration and deployment impact are considered.
- Review: independent review is performed for high-risk or explicitly requested changes.
- Completion: report exact checks and any unverified items.

Never mark a gate passed without evidence. A checklist is not a substitute for executing tests.
