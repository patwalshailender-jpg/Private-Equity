---
description: "Process a distribution notice end to end"
argument-hint: "<notice file>"
---

Use the `pe-cash-events` skill from this plugin. Run the seven-step workflow for a distribution.

Input: the text typed after the command.

Rules:
- Apply the accounting policies in `references/policies.md` and state any override.
- Compute all arithmetic with the functions in `references/calculations.md` (run in Python) or spreadsheet formulas, and cross-check before output.
- Cite the source document ID for every figure; present results in a table ready for internal use.
