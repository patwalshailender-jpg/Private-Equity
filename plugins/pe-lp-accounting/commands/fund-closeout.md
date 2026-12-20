---
description: "Wind down and close out a fund"
argument-hint: "<fund code>"
---

Use the `pe-fund-closeout` skill from this plugin. Run the seven close-out steps.

Input: the text typed after the command.

Rules:
- Apply the accounting policies in `references/policies.md` and state any override.
- Compute all arithmetic with the functions in `references/calculations.md` (run in Python) or spreadsheet formulas, and cross-check before output.
- Cite the source document ID for every figure; present results in a table ready for internal use.
