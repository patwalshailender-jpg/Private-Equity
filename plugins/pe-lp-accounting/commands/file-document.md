---
description: "File and index a PE fund document in the standard folder tree"
argument-hint: "<file> [fund code]"
---

Use the `pe-documents` skill from this plugin. File the document, compute its hash, add the register row and route it.

Input: the text typed after the command.

Rules:
- Apply the accounting policies in `references/policies.md` and state any override.
- Compute all arithmetic with the functions in `references/calculations.md` (run in Python) or spreadsheet formulas, and cross-check before output.
- Cite the source document ID for every figure; present results in a table ready for internal use.
