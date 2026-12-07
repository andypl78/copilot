---
name: test-scope-optimizer
description: >-
  Use after code changes or during debugging to choose focused tests and checks
  before expensive full-suite verification.
---

# Test scope optimizer

1. Identify changed behavior, impacted modules, and test conventions.
2. Run the most directly relevant test file or package first, except for
   configuration tests, which must not be run.
3. Use existing commands and avoid noisy output; preserve failure details.
4. Expand to integration/full suites for shared APIs, risky changes, or release
   requirements.
5. Never suppress failing tests or skip required checks merely to save tokens.
6. Report exact commands, pass/fail/not-run status, and residual coverage risk.
7. Parse changed YAML/YML files and check changed Markdown against all lint
   rules, including MD060. Disable rules only with approval.
