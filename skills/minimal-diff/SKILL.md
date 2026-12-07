---
name: minimal-diff
description: >-
  Use when implementing small features, fixing bugs, or editing code with
  minimal scope and minimal unrelated changes.
---

# Minimal diff

1. Define the observable acceptance criterion.
2. Follow local conventions; reuse existing helpers and APIs.
3. Modify only files necessary to satisfy the criterion.
4. Avoid unrelated formatting, renames, refactors, dependency upgrades, and
   generated files.
5. Update directly affected documentation and the project changelog.
6. Inspect the final diff for accidental changes.
7. Verify changed behavior and report any intentional omissions.
