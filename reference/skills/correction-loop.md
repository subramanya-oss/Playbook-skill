# Correction Loop Playbook

1. Read the latest review report.
2. Group findings by root cause and severity.
3. Confirm each finding against current code before changing it.
4. Fix Critical and High findings first, then relevant Medium/Low findings within scope.
5. Add regression tests that reproduce defects where practical.
6. Do not silence tests, weaken validation or change expected behaviour merely to obtain a pass.
7. Re-run focused checks.
8. Request or perform another read-only review of the corrected diff.
9. Continue until no Critical/High findings remain or explain why a finding cannot safely be resolved.
10. Report fixed, deferred, disputed and unverified findings separately.
