# Final Regression Playbook

1. Inspect the final diff and changed-file list.
2. Identify relevant format, lint, typecheck, unit, integration, build and end-to-end commands from project documentation/configuration.
3. Run the narrowest useful tests first, then broader regression checks proportionate to risk.
4. Verify migrations, generated artifacts, API compatibility and configuration changes where relevant.
5. Check UI state coverage, responsive behaviour and accessibility for user-facing changes.
6. Review security/privacy and operational impact.
7. Confirm no secrets, debug code, accidental generated files or unrelated changes were introduced.
8. Record exact commands and outcomes. Never report a check that was not run.
9. List blocked checks and residual risks.
