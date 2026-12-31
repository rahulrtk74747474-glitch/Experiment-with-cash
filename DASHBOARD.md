# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-31
- **Last attempted price check:** 2026-12-31T23:43:22.155177+05:30
- **Prices independently verified:** 23/28
- **Prices missing:** 5
- **Last successfully processed trade session:** 2026-10-14T02:00:59.959625+05:30
- **Trade-processing status:** outside_market_window

**Important:** The verified close is from Angel One. A missing price stays missing; previous trade prices are NOT marked as current. Total equity and P&L below are from the last *fully processed* session and may be stale.

## Open simulated holdings — last verified NSE close

| Stock | Qty | Buy ₹ | Verified Angel close ₹ | Close date | Verified unrealised ₹ | Status |
| --- | ---: | ---: | ---: | --- | ---: | --- |
| DIL | 7692 | ₹0.65 | — | — | — | **Price unavailable — previous quote stale** |
| FCONSUMER | 22727 | ₹0.22 | — | — | — | **Price unavailable — previous quote stale** |
| GENSOL | 516 | ₹9.68 | ₹8.57 | 2026-12-31 | ₹-572.76 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹3.91 | 2026-12-31 | ₹-2,128.60 | Verified |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹112.00 | 2026-12-31 | ₹-1,301.85 | Verified |

## Previous fully processed ledger (historical)

| Metric | Historical value |
| --- | ---: |
| Cash | ₹60,014.37 |
| Portfolio equity (NOT current) | ₹100,000.00 |
| Last processed P&L | ₹0.00 |
| Open trades | 8 |
| Closed trades | 0 |

## All scanned symbols and Angel One price checks

| Symbol | Scanner | Existing holding | Angel close ₹ | Status / reason |
| --- | :---: | :---: | ---: | --- |
| BOSCHLTD | Yes | No | ₹2,855.00 | Verified |
| ESSARSHPNG | Yes | No | ₹13.79 | Verified |
| RAMCOCEM | Yes | No | ₹681.85 | Verified |
| NAVKARCORP | Yes | No | ₹76.32 | Verified |
| FEL | Yes | No | ₹0.28 | Verified |
| GULPOLY | Yes | No | ₹132.51 | Verified |
| ELLEN | Yes | No | ₹225.00 | Verified |
| SALASAR | Yes | No | ₹3.95 | Verified |
| KPIGREEN | Yes | No | ₹255.15 | Verified |
| HIRECT | Yes | No | ₹550.15 | Verified |
| PARSVNATH | Yes | No | ₹1.78 | Verified |
| OSIAHYPER | Yes | No | ₹1.12 | Verified |
| GVKPIL | Yes | No | ₹1.65 | Verified |
| IMPEXFERRO | Yes | No | ₹4.17 | Verified |
| RELINFRA | Yes | No | ₹49.48 | Verified |
| GENCON | Yes | No | ₹12.80 | Verified |
| NARMADA | Yes | No | ₹6.17 | Verified |
| FOODLINK | Yes | No | ₹140.53 | Verified |
| AIRAN | Yes | No | ₹11.46 | Verified |
| WAAREERTL | Yes | No | ₹545.05 | Verified |
| V2RETAIL | No | Yes | ₹112.00 | Verified |
| RAJVIR | No | Yes | — | No exact NSE equity token found in instrument master for RAJVIR |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-12-31; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for DIL on 2026-12-31; got 0 |
| MORARJEE | No | Yes | ₹3.91 | Verified |
| GENSOL | No | Yes | ₹8.57 | Verified |
| NAGAFERT | No | Yes | — | No exact NSE equity token found in instrument master for NAGAFERT |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
