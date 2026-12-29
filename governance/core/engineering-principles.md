# Engineering Principles

1. Understand before changing: inspect the relevant code, tests, dependencies, runtime and conventions.
2. Preserve contracts: APIs, schemas, wire formats, authentication, authorization, data ownership and compatibility.
3. Prefer the simplest design that satisfies documented requirements.
4. Make boundaries explicit: domain, application, infrastructure, transport and presentation concerns should not be mixed without a reason.
5. Validate untrusted input at boundaries; authorize every protected operation server-side.
6. Treat errors as designed outcomes. Preserve useful context without leaking secrets.
7. Make concurrency, lifecycle, retries, idempotency, cancellation and resource ownership explicit where relevant.
8. Design for observability without logging credentials, tokens, personal data or sensitive payloads.
9. Automate repeatable checks and document only decisions that help future maintainers.
10. Keep changes focused and reversible. Avoid broad rewrites unrelated to the requested outcome.
11. Verify assumptions against source, tests, configuration and runtime evidence.
12. Explain trade-offs and unresolved risks honestly.
