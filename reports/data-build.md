# Data build — 2027-01-02 03:31 UTC

| Step | Result | Detail |
|---|---|---|
| SEC ticker list | PASS | HTTP 200, 7769 companies |
| SEC financials, all companies (years 2024–2026) | FAIL | 7585 companies; 2026 values found — revenue 462, cogs 354, gross 300, opIncome 444, netIncome 554, ocf 529, capex 343, interest 106, assets 17, equity 18, debtLT 10, debtST 5, cash 18, shares 679 |
| Gaps filled from full company records (S&P 500 + Nasdaq-100) | FAIL | 511 companies had gaps, 1329 numbers filled; still missing revenue/profit/assets: ABBV, ABNB, ABT, ACGL, ADBE, ADM, AEE, AEP, AFL, AIG, AIZ, AJG, AKAM, ALAB, ALB, ALGN, ALL, ALLE, ALNY, AMD … |
| Nasdaq stock list (price, market value, industry) | FAIL | HTTP 0, 0 stocks, with industry: 0 — Nasdaq not answering; price/market value/sector kept from the previous file (2027-01-01) |
| Companies with BOTH SEC financials and a live price | PASS | 6383 tickers (prices from the previous file) |
| 1-year price history, S&P 500 + Nasdaq-100 | FAIL | Nasdaq not answering — skipped; kept 510 from the previous file (2027-01-01) |
| Data file written | PASS | data/fundamentals.json, 3.7 MB, 7488 companies |

**3 of 7 steps passed.** Took 8 min.
