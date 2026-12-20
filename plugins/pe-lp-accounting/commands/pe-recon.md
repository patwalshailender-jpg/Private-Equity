---
description: "Run reconciliations R1-R8"
argument-hint: "<period end> [R-number]"
---

Use the `pe-fund-accounting` skill from this plugin. Run the requested reconciliations and update the break log.

Input: the text typed after the command.

Rules:
- Apply the accounting policies in `references/policies.md` and state any override.
- Compute all arithmetic with the functions in `references/calculations.md` (run in Python) or spreadsheet formulas, and cross-check before output.
- Cite the source document ID for every figure; present results in a table ready for internal use.
