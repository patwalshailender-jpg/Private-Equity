# PE LP Accounting plugin

End-to-end private equity for the investor (Limited Partner), from fund due diligence to fund close-out, working with IFRS Accounting Standards, ILPA reporting templates and the IPEV Valuation Guidelines.

> **Independent community plugin.** Not affiliated with, endorsed by or sponsored by Anthropic, the IFRS Foundation, ILPA, IPEV or Microsoft. These names are used only to describe compatibility and the published standards and references the plugin works with.

> **Disclaimer:** This plugin provides professional support for qualified finance teams. It is not accounting, audit, tax, legal or investment advice. All outputs, including figures, journal entries and IFRS disclosures, must be reviewed and approved by a qualified accountant before use. IFRS references should be confirmed against the current IFRS Accounting Standards as published by the IFRS Foundation.


## Contents

| Folder | What it holds |
|---|---|
| `skills/` | 12 skills, one per module (loaded automatically when relevant) |
| `commands/` | 43 slash commands |
| `references/` | Accounting policy defaults (P1-P16), journal library (J1-J22), document taxonomy, controls (C1-C14) and reconciliations (R1-R8) |
| `references/calculations.md` | Deterministic calculations: XIRR, DPI / RVPI / TVPI, KS-PME, unfunded, NAV roll-forward, management fee, European waterfall |
| `references/templates.md` | Column layouts: fund master, cash-flow ledger, NAV history, document register, break log, GL mapping, journal export, compliance tracker, WHT register |
| Repository `tools/` folder | Command-line calculator, CSV templates, unit and benchmark tests (kept outside the plugin folder) |
| `VALIDATION.md` | Latest validation report: 33 of 33 checks passed |

## Skills and commands

| Skill | Commands |
|---|---|
| pe-documents | `/file-document`, `/notice-register`, `/doc-search` |
| pe-fund-onboarding | `/fund-dd`, `/ic-commitment-memo`, `/onboard-fund`, `/policy-setup` |
| pe-cash-events | `/process-call`, `/process-distribution`, `/cv-election` |
| pe-fund-accounting | `/pe-journals`, `/pe-recon`, `/break-log`, `/audited-trueup` |
| pe-valuation | `/nav-rollforward`, `/valuation-memo`, `/nav-backtest` |
| pe-nav-reporting | `/nav-pack`, `/pe-performance`, `/commitment-report`, `/look-through`, `/pe-dashboard`, `/pe-mgmt-pack` |
| pe-ifrs-reporting | `/pe-disclosures`, `/level3-rollforward`, `/ifrs18-map`, `/disclosure-checklist` |
| pe-fees-carry | `/fee-check`, `/waterfall-check`, `/fee-query-letter` |
| pe-liquidity-tax | `/cash-forecast`, `/pacing-model`, `/pe-budget`, `/fx-exposure`, `/wht-tracker` |
| pe-secondaries | `/secondary-pricing`, `/secondary-accounting`, `/lp-transfer` |
| pe-compliance-audit | `/pe-audit-pack`, `/audit-query-response`, `/compliance-tracker`, `/side-letter-check` |
| pe-fund-closeout | `/fund-closeout` |

## Recommended connectors

Connect in Claude settings (not bundled): document storage (SharePoint / OneDrive or Google Drive) for the document vault, email (Outlook or Gmail) for notice intake, and your ERP if a connector exists. Without connectors the plugin works on uploaded files and produces outputs for manual filing and upload.

## Before first use

1. Fill `references/templates.md` (section gl_mapping) with your chart of accounts.
2. Review `references/policies.md` and record any overrides with `/policy-setup`.
3. Onboard each fund with `/onboard-fund`.
4. Ask Claude to run the benchmark in `references/calculations.md` with its Python tool and confirm it returns the expected value before first use.

IFRS paragraph references should be confirmed against the current published standards by your technical accounting team before external use.

## Licence

MIT. See [LICENSE.txt](LICENSE.txt).

## Privacy

The plugin stores and transmits no data. See [PRIVACY.md](PRIVACY.md).
