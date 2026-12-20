# PE Plugins marketplace

An independent community plugin marketplace, for use with Claude, containing **pe-lp-accounting**: end-to-end investor-side private equity accounting, reporting and IFRS compliance.

> **Independent community plugin.** Not affiliated with, endorsed by or sponsored by Anthropic, the IFRS Foundation, ILPA, IPEV or Microsoft. These names are used only to describe compatibility and the published standards and references the plugin works with.

> **Disclaimer:** This plugin provides professional support for qualified finance teams. It is not accounting, audit, tax, legal or investment advice. All outputs, including figures, journal entries and IFRS disclosures, must be reviewed and approved by a qualified accountant before use. IFRS references should be confirmed against the current standards at https://www.ifrs.org.



## Validation checks

**Last validated:** 24 November 2026 · **Version:** 1.0.5 · **Result:** 33 of 33 automated checks passed · [Full report](plugins/pe-lp-accounting/VALIDATION.md)

| Test suite | Checks | Result |
|---|---|---|
| Independent benchmarks (`tools/tests/validate_benchmarks.py`) | 19 | ✅ 19 passed |
| Built-in self-test (`tools/scripts/pe_calcs.py selftest`) | 9 | ✅ 9 passed |
| Unit tests (`tools/tests/test_pe_calcs.py`) | 5 | ✅ 5 passed |
| **Total** | **33** | **✅ 33 passed** |

| Area | What was tested | Result |
|---|---|---|
| IRR | published spreadsheet XIRR reference example (37.3363%), closed-form 2-year case, loss-making fund (-20%) | ✅ Exact match |
| DPI / RVPI / TVPI | Sample fund; fund with no distributions | ✅ Exact match |
| PME (Kaplan-Schoar) | Fund 1.5x vs index 1.2x = 1.25 | ✅ Exact match |
| NAV roll-forward | Cash flows after GP report date, FX 0.385, manual adjustment | ✅ Exact match |
| Management fee | Actual/365 day count, side-letter discount, offsets floored at zero | ✅ Exact match |
| Carried interest | Full catch-up, partial catch-up, compounded 5-year hurdle, no catch-up | ✅ Exact match |
| Controls | Pro-rata call share; rejection of invalid cash flows | ✅ Working |
| Sample fund (end to end) | DPI 0.50x, RVPI 0.74x, TVPI 1.24x, net IRR 6.54% | ✅ Exact match |

| IFRS reference review | Finding |
|---|---|
| IFRS 9 4.1.4 / IAS 32.16A (FVOCI not available for fund units) | ✅ Confirmed: IFRS Interpretations Committee agenda decision, Sept 2017 |
| IFRS 12.24-31 (maximum exposure to loss) | ✅ Confirmed |
| IAS 28.18-19 (fair value option) | 🔄 Updated in v1.0.1 for the IASB amendments of 26 June 2026 and the IFRS 18 transition election |

**Limitations:** the European waterfall is a single-contribution-date reasonableness check; accounting policy defaults require approval by your technical accounting function; extraction from real LPAs and GP notices should be validated on live documents. Outputs are professional support only, not accounting, audit, tax or investment advice.

**Re-run the checks:** the validation benchmarks, the calculation self-test and the unit tests are in the `tools/` folder.

## Repository layout

```
.claude-plugin/marketplace.json        Marketplace catalogue
plugins/pe-lp-accounting/
  .claude-plugin/plugin.json           Plugin manifest
  skills/<12 skills>/SKILL.md
  commands/<43 commands>.md
  references/                          Policies, journals, taxonomy, controls
  scripts/pe_calcs.py                  Calculations
  templates/                           CSV schemas
  tests/                               Unit tests
```

## Use

Add this repository as a plugin marketplace in Claude, then enable the `pe-lp-accounting` plugin. In the Claude app, an organisation owner can do this in the organisation's plugin area for all members. A private repository works for your organisation as long as users have access to it.

## Update

Raise `version` in both `marketplace.json` and the plugin manifest, then publish the change to the repository.

## Test

The unit tests are in the `tools/tests` folder.

## Licence

MIT. See [LICENSE](LICENSE).

## Privacy

The plugin stores and transmits no data. See [PRIVACY.md](PRIVACY.md).
