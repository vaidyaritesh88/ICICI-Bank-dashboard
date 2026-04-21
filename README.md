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
| Upside | 2.32% | 18.3% | 1,019,687 | 19.3% |
| Base | 2.23% | 17.3% | 928,552 | 17.6% |
| Downside | 1.96% | 15.1% | 778,105 | 16.2% |

FY26 values are identical across scenarios — analyst judgement diverges only from FY27 onward.

## Source model

Extracted from `20260421_ICICI Bank_Model.xlsm` (analyst financial model, not included in this repo).

## Notes on the data

- RoAA / RoAE for FY19 (~0.4% / ~3%) are historically accurate — ICICI corporate NPA crisis year.
- CASA Ratio and LDR computed from BS absolutes (not the Ratios sheet) to avoid junk values in very early years.
- Total Provisions = sum of four IS rows (loans/NPAs + standard assets + other + investment depreciation).
- Equity on BS = Net Worth (excludes preference capital).
