---
name: context-optimizer
description: Use when a repository task risks excessive context, repeated reads, broad exploration, or long agent sessions; reduce unnecessary input while preserving correctness.
---
# Context optimizer
1. Identify the specific question and evidence needed before invoking tools.
2. Reuse paths, symbols, and error details already supplied.
3. Search filenames/symbols first; inspect small relevant ranges, then expand only if needed.
4. Exclude vendor, generated, lockfile, and build output from discovery unless directly relevant.
5. Avoid repeating identical reads or searches; track established findings within the session.
6. If the session becomes unwieldy, summarize confirmed facts, changed files, remaining questions, and verification before starting a fresh chat.
7. Never omit essential context, security checks, or validation for token savings.
