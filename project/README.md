# Final project: Reject or pass v2.5 (hardened)

Review and harden your Reject or pass app: a threat model of every route, a real crash found by fuzzing and fixed at the root, no SQL or HTML injection, security headers, a wrong-key lockout, privacy for strangers and 8 security checks in CI. 8 of 8 guardian-ready checks = Level 11 Guardian.

## Rubric
- project/THREATS.md (every route)
- tools/fuzz.py + tools/harden.py (the root fix)
- tools/sqli.py + tools/sec_check.py (8 checks)
- app/secure.py: headers, lockout, privacy
- .github/workflows/security.yml + 40 of 40 tests
- CHANGELOG v2.5, project/SECURITY_REPORT.md + SECURITY.md, Guardian-ready 8 of 8
