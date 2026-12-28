# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-28
- **Last attempted price check:** 2026-12-29T02:25:55.257595+05:30
- **Prices independently verified:** 23/27
- **Prices missing:** 4
- **Last successfully processed trade session:** 2026-10-14T02:00:59.959625+05:30
- **Trade-processing status:** outside_market_window

**Important:** The verified close is from Angel One. A missing price stays missing; previous trade prices are NOT marked as current. Total equity and P&L below are from the last *fully processed* session and may be stale.

## Open simulated holdings — last verified NSE close

| Stock | Qty | Buy ₹ | Verified Angel close ₹ | Close date | Verified unrealised ₹ | Status |
| --- | ---: | ---: | ---: | --- | ---: | --- |
| DIL | 7692 | ₹0.65 | — | — | — | **Price unavailable — previous quote stale** |
| FCONSUMER | 22727 | ₹0.22 | — | — | — | **Price unavailable — previous quote stale** |
| GENSOL | 516 | ₹9.68 | ₹8.56 | 2026-12-28 | ₹-577.92 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹4.07 | 2026-12-28 | ₹-2,011.16 | Verified |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | ₹4.70 | 2026-12-28 | ₹-489.09 | Verified |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹121.64 | 2026-12-28 | ₹-983.73 | Verified |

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
| DBEIL | Yes | No | ₹4.90 | Verified |
| FINCABLES | Yes | No | ₹994.90 | Verified |
| SAKUMA | Yes | No | ₹1.54 | Verified |
| VERANDA | Yes | No | ₹14.30 | Verified |
| PPL | Yes | No | ₹188.67 | Verified |
| PARSVNATH | Yes | No | ₹1.87 | Verified |
| OSIAHYPER | Yes | No | ₹1.18 | Verified |
| GVKPIL | Yes | No | ₹1.74 | Verified |
| V2RETAIL | Yes | Yes | ₹121.64 | Verified |
| NEWGEN | Yes | No | ₹361.05 | Verified |
| DWARKESH | Yes | No | ₹42.82 | Verified |
| TANLA | Yes | No | ₹527.85 | Verified |
| IMPEXFERRO | Yes | No | ₹4.41 | Verified |
| DREAMFOLKS | Yes | No | ₹53.07 | Verified |
| PRINCEPIPE | Yes | No | ₹237.25 | Verified |
| ESSARSHPNG | Yes | No | ₹14.12 | Verified |
| MEIL | Yes | No | ₹205.51 | Verified |
| TERASOFT | Yes | No | ₹225.60 | Verified |
| DISHTV | Yes | No | ₹1.62 | Verified |
| PASHUPATI | Yes | No | ₹13.62 | Verified |
| RAJVIR | No | Yes | ₹4.70 | Verified |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-12-28; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for DIL on 2026-12-28; got 0 |
| MORARJEE | No | Yes | ₹4.07 | Verified |
| GENSOL | No | Yes | ₹8.56 | Verified |
| NAGAFERT | No | Yes | — | No exact NSE equity token found in instrument master for NAGAFERT |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
