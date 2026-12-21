# Data build — 2026-12-21 15:09 UTC

| Step | Result | Detail |
|---|---|---|
| SEC ticker list | PASS | HTTP 200, 7938 companies |
| SEC financials, all companies (years 2023–2025) | PASS | 8197 companies; 2025 values found — revenue 4731, cogs 2975, gross 2447, opIncome 4698, netIncome 5966, ocf 5824, capex 3596, interest 1098, assets 6251, equity 5858, debtLT 2750, debtST 1675, cash 5019, shares 5407 |
| Gaps filled from full company records (S&P 500 + Nasdaq-100) | PASS | 204 companies had gaps, 112 numbers filled; still missing revenue/profit/assets: APA, ASML, CCEP, DTE, FER, FITB, GS, HONA, MS, RF, SKYD, SYF, SYY, TFC, TRI, VMRK, VYLR, WFC, XEL, XOM |
| Nasdaq stock list (price, market value, industry) | FAIL | HTTP 0, 0 stocks, with industry: 0 — Nasdaq not answering; price/market value/sector kept from the previous file (2026-12-17) |
| Companies with BOTH SEC financials and a live price | PASS | 6402 tickers (prices from the previous file) |
| 1-year price history, S&P 500 + Nasdaq-100 | FAIL | Nasdaq not answering — skipped; kept 510 from the previous file (2026-12-17) |
| Data file written | PASS | data/fundamentals.json, 4.9 MB, 7978 companies |

**5 of 7 steps passed.** Took 5 min.
