# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-29
- **Last attempted price check:** 2026-12-29T23:48:16.922425+05:30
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
| GENSOL | 516 | ₹9.68 | ₹8.96 | 2026-12-29 | ₹-371.52 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹4.27 | 2026-12-29 | ₹-1,864.36 | Verified |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹115.81 | 2026-12-29 | ₹-1,176.12 | Verified |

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
| BOSCHLTD | Yes | No | ₹2,800.00 | Verified |
| PPL | Yes | No | ₹188.78 | Verified |
| ESSARSHPNG | Yes | No | ₹14.05 | Verified |
| TERASOFT | Yes | No | ₹224.95 | Verified |
| DWARKESH | Yes | No | ₹42.66 | Verified |
| SHK | Yes | No | ₹121.15 | Verified |
| SAKUMA | Yes | No | ₹1.53 | Verified |
| FINPIPE | Yes | No | ₹128.42 | Verified |
| COFFEEDAY | Yes | No | ₹25.24 | Verified |
| GIPCL | Yes | No | ₹140.54 | Verified |
| DREAMFOLKS | Yes | No | ₹52.16 | Verified |
| NARMADA | Yes | No | ₹6.55 | Verified |
| VIKASECO | Yes | No | ₹0.75 | Verified |
| RAMCOCEM | Yes | No | ₹695.00 | Verified |
| TANLA | Yes | No | ₹519.50 | Verified |
| PARSVNATH | Yes | No | ₹1.84 | Verified |
| OSIAHYPER | Yes | No | ₹1.16 | Verified |
| NEWGEN | Yes | No | ₹354.90 | Verified |
| GVKPIL | Yes | No | ₹1.71 | Verified |
| IMPEXFERRO | Yes | No | ₹4.33 | Verified |
| V2RETAIL | No | Yes | ₹115.81 | Verified |
| RAJVIR | No | Yes | — | No exact NSE equity token found in instrument master for RAJVIR |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-12-29; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for DIL on 2026-12-29; got 0 |
| MORARJEE | No | Yes | ₹4.27 | Verified |
| GENSOL | No | Yes | ₹8.96 | Verified |
| NAGAFERT | No | Yes | — | No exact NSE equity token found in instrument master for NAGAFERT |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
