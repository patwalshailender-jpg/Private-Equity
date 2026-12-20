---
description: "Find a PE document by fund, type, period or reference"
argument-hint: "<query>"
---

Use the `pe-documents` skill from this plugin. Search the register first, then return file paths.

Input: the text typed after the command.

Rules:
- Apply the accounting policies in `references/policies.md` and state any override.
- Compute all arithmetic with the functions in `references/calculations.md` (run in Python) or spreadsheet formulas, and cross-check before output.
- Cite the source document ID for every figure; present results in a table ready for internal use.
