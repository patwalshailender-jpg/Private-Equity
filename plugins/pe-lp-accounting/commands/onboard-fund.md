---
description: "Abstract the LPA and side letter into the fund master"
argument-hint: "<LPA file> [side letter]"
---

Use the `pe-fund-onboarding` skill from this plugin. Complete section 3 of the skill.

Input: the text typed after the command.

Rules:
- Apply the accounting policies in `references/policies.md` and state any override.
- Compute all arithmetic with the functions in `references/calculations.md` (run in Python) or spreadsheet formulas, and cross-check before output.
- Cite the source document ID for every figure; present results in a table ready for internal use.
