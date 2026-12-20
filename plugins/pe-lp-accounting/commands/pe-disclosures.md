---
description: "Draft IFRS notes for PE interests"
argument-hint: "<year or period end>"
---

Use the `pe-ifrs-reporting` skill from this plugin. Produce all notes in the outputs table.

Input: the text typed after the command.

Rules:
- Apply the accounting policies in `references/policies.md` and state any override.
- Compute all arithmetic with the functions in `references/calculations.md` (run in Python) or spreadsheet formulas, and cross-check before output.
- Cite the source document ID for every figure; present results in a table ready for internal use.
