---
description: "Map PE income and expenses to IFRS 18 categories"
argument-hint: "<period end>"
---

Use the `pe-ifrs-reporting` skill from this plugin. Produce current vs IFRS 18 presentation.

Input: the text typed after the command.

Rules:
- Apply the accounting policies in `references/policies.md` and state any override.
- Compute all arithmetic with the functions in `references/calculations.md` (run in Python) or spreadsheet formulas, and cross-check before output.
- Cite the source document ID for every figure; present results in a table ready for internal use.
