# Data build — 2026-12-24 03:20 UTC

| Step | Result | Detail |
|---|---|---|
| SEC ticker list | PASS | HTTP 200, 7940 companies |
| SEC financials, all companies (years 2023–2025) | PASS | 8199 companies; 2025 values found — revenue 4732, cogs 2975, gross 2447, opIncome 4699, netIncome 5967, ocf 5825, capex 3597, interest 1098, assets 6252, equity 5860, debtLT 2751, debtST 1676, cash 5021, shares 5408 |
| Gaps filled from full company records (S&P 500 + Nasdaq-100) | PASS | 204 companies had gaps, 112 numbers filled; still missing revenue/profit/assets: APA, ASML, CCEP, DTE, FER, FITB, GS, HONA, MS, RF, SKYD, SYF, SYY, TFC, TRI, VMRK, VYLR, WFC, XEL, XOM |
| Nasdaq stock list (price, market value, industry) | FAIL | HTTP 0, 0 stocks, with industry: 0 — Nasdaq not answering; price/market value/sector kept from the previous file (2026-12-23) |
| Companies with BOTH SEC financials and a live price | PASS | 6401 tickers (prices from the previous file) |
| 1-year price history, S&P 500 + Nasdaq-100 | FAIL | Nasdaq not answering — skipped; kept 510 from the previous file (2026-12-23) |
| Data file written | PASS | data/fundamentals.json, 4.9 MB, 7963 companies |

**5 of 7 steps passed.** Took 5 min.
