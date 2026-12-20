---
description: "Draft responses to auditor queries"
argument-hint: "<query list>"
---

Use the `pe-compliance-audit` skill from this plugin. Answer each query with evidence references.

Input: the text typed after the command.

Rules:
- Apply the accounting policies in `references/policies.md` and state any override.
- Compute all arithmetic with the functions in `references/calculations.md` (run in Python) or spreadsheet formulas, and cross-check before output.
- Cite the source document ID for every figure; present results in a table ready for internal use.
