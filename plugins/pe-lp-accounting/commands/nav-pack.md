---
description: "Build the quarterly NAV pack"
argument-hint: "<reporting date>"
---

Use the `pe-nav-reporting` skill from this plugin. Produce the fund schedule workbook.

Input: the text typed after the command.

Rules:
- Apply the accounting policies in `references/policies.md` and state any override.
- Compute all arithmetic with the functions in `references/calculations.md` (run in Python) or spreadsheet formulas, and cross-check before output.
- Cite the source document ID for every figure; present results in a table ready for internal use.
