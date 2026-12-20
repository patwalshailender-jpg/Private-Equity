---
description: "True up Q4 estimate to audited fund FS"
argument-hint: "<fund code> <audited FS file>"
---

Use the `pe-fund-accounting` skill from this plugin. Run R6 and prepare J14.

Input: the text typed after the command.

Rules:
- Apply the accounting policies in `references/policies.md` and state any override.
- Compute all arithmetic with the functions in `references/calculations.md` (run in Python) or spreadsheet formulas, and cross-check before output.
- Cite the source document ID for every figure; present results in a table ready for internal use.
