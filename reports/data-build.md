# Data build — 2026-12-31 03:43 UTC

| Step | Result | Detail |
|---|---|---|
| SEC ticker list | PASS | HTTP 200, 7932 companies |
| SEC financials, all companies (years 2023–2025) | PASS | 8202 companies; 2025 values found — revenue 4736, cogs 2978, gross 2451, opIncome 4704, netIncome 5972, ocf 5830, capex 3601, interest 1100, assets 6254, equity 5862, debtLT 2751, debtST 1676, cash 5023, shares 5412 |
| Gaps filled from full company records (S&P 500 + Nasdaq-100) | PASS | 204 companies had gaps, 112 numbers filled; still missing revenue/profit/assets: APA, ASML, CCEP, DTE, FER, FITB, GS, HONA, MS, RF, SKYD, SYF, SYY, TFC, TRI, VMRK, VYLR, WFC, XEL, XOM |
| Nasdaq stock list (price, market value, industry) | FAIL | HTTP 0, 0 stocks, with industry: 0 — Nasdaq not answering; price/market value/sector kept from the previous file (2026-12-30) |
| Companies with BOTH SEC financials and a live price | PASS | 6398 tickers (prices from the previous file) |
| 1-year price history, S&P 500 + Nasdaq-100 | FAIL | Nasdaq not answering — skipped; kept 510 from the previous file (2026-12-30) |
| Data file written | PASS | data/fundamentals.json, 4.9 MB, 7953 companies |

**5 of 7 steps passed.** Took 5 min.
