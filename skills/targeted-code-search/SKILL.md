---
name: targeted-code-search
description: Use for locating functions, types, routes, errors, references, and ownership in large repositories without reading entire directories or files.
---
# Targeted code search
1. Search known file paths or filenames before content.
2. Search exact symbol/error strings with a bounded result count; use rg --files and rg -n when available.
3. Exclude common noise: node_modules, dist, build, coverage, .git, generated outputs; do not exclude suspected source files.
4. Open the smallest useful surrounding range and follow direct imports/callers.
5. Broaden scope only if targeted search fails or architecture requires it.
6. Never pipe unbounded logs or huge minified files into chat.
