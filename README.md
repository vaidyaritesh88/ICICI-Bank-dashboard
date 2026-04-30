# ICICI Bank Financial Dashboard

Self-contained interactive HTML dashboard summarising ICICI Bank's financials — DuPont decomposition, key ratios, growth, loan segments, P&L, balance sheet — with live Base / Upside / Downside scenario switching for the forecast period.

## Quick start

Open [`index_data.html`](index_data.html) in any modern browser. The dashboard loads `data_data.js` (financial data) from the same folder; no server needed.

## What's included

| File | Purpose |
|---|---|
| `index_data.html` | Dashboard shell (tabs, tables, charts, scenario dropdown) |
| `data_data.js` | Extracted financial data (annual, quarterly, loan mix, scenarios) |
| `ICICI_Bank_Dashboard_Data_20260421_ICICIB.html` | Version-stamped archive of the above |
| `scenario_{base,upside,downside}.json` | Raw per-scenario forecast slices (FY26-FY30) |

## Tabs

1. **Annual** — DuPont, key ratios, growth & CASA + charts (FY07-FY30). Scenario dropdown switches FY26-FY30 forecast values live.
2. **Quarterly** — Same structure, 3Q15-4Q26.
3. **Loan Segments** — 5-bucket ICICI view (Retail / Rural / Business Banking / Domestic Corporate / Overseas), with retail sub-mix and a full YoY growth table mirroring the absolute breakup.
4. **Data** — Full P&L, balance sheet, CAGR summary.
5. **Notes** — Sources, definitions, data caveats.

## Scenario spread (FY30)

| Scenario | RoAA | RoAE | PAT (INR mn) | Loan growth |
|---|---|---|---|---|
| Upside | 2.32% | 18.2% | 1,012,305 | 18.8% |
| Base | 2.24% | 17.2% | 920,170 | 17.1% |
| Downside | 1.95% | 15.1% | 774,486 | 15.7% |

FY26 is now actual — scenarios diverge from FY27 onward.

## Source model

Extracted from `20260423_ICICI Bank_Model.xlsm` (analyst financial model, not included in this repo).
4QFY26 and FY26 are now reported actuals.

## Notes on the data

- RoAA / RoAE for FY19 (~0.4% / ~3%) are historically accurate — ICICI corporate NPA crisis year.
- CASA Ratio and LDR computed from BS absolutes (not the Ratios sheet) to avoid junk values in very early years.
- Total Provisions = sum of four IS rows (loans/NPAs + standard assets + other + investment depreciation).
- Equity on BS = Net Worth (excludes preference capital).
