# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-22
- **Last attempted price check:** 2026-12-22T23:11:32.599084+05:30
- **Prices independently verified:** 21/27
- **Prices missing:** 6
- **Last successfully processed trade session:** 2026-10-14T02:00:59.959625+05:30
- **Trade-processing status:** outside_market_window

**Important:** The verified close is from Angel One. A missing price stays missing; previous trade prices are NOT marked as current. Total equity and P&L below are from the last *fully processed* session and may be stale.

## Open simulated holdings — last verified NSE close

| Stock | Qty | Buy ₹ | Verified Angel close ₹ | Close date | Verified unrealised ₹ | Status |
| --- | ---: | ---: | ---: | --- | ---: | --- |
| DIL | 7692 | ₹0.65 | — | — | — | **Price unavailable — previous quote stale** |
| FCONSUMER | 22727 | ₹0.22 | — | — | — | **Price unavailable — previous quote stale** |
| GENSOL | 516 | ₹9.68 | ₹8.67 | 2026-12-22 | ₹-521.16 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹4.51 | 2026-12-22 | ₹-1,688.20 | Verified |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹125.89 | 2026-12-22 | ₹-843.48 | Verified |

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
| SINGERIND | Yes | No | ₹75.00 | Verified |
| AMBUJACEM | Yes | No | ₹323.70 | Verified |
| TERASOFT | Yes | No | ₹236.70 | Verified |
| 20MICRONS | Yes | No | ₹164.90 | Verified |
| PARSVNATH | Yes | No | ₹1.96 | Verified |
| OSIAHYPER | Yes | No | ₹1.24 | Verified |
| GULPOLY | Yes | No | ₹138.70 | Verified |
| APTUS | Yes | No | ₹155.34 | Verified |
| PRINCEPIPE | Yes | No | ₹247.25 | Verified |
| ORIENTCEM | Yes | No | ₹103.44 | Verified |
| IMPEXFERRO | Yes | No | ₹4.50 | Verified |
| BHAGYANGR | Yes | No | ₹55.52 | Verified |
| TURTLEMINT | Yes | No | ₹54.75 | Verified |
| ARSSBL | Yes | No | ₹427.50 | Verified |
| INDIAGLYCO | Yes | No | ₹236.15 | Verified |
| CEREBRAINT | Yes | No | — | No exact NSE equity token found in instrument master for CEREBRAINT |
| JYOTISTRUC | Yes | No | ₹9.16 | Verified |
| PASHUPATI | Yes | No | ₹15.29 | Verified |
| RAJVIR | Yes | Yes | — | No exact NSE equity token found in instrument master for RAJVIR |
| FISCHER | Yes | No | ₹19.11 | Verified |
| V2RETAIL | No | Yes | ₹125.89 | Verified |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-12-22; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for DIL on 2026-12-22; got 0 |
| MORARJEE | No | Yes | ₹4.51 | Verified |
| GENSOL | No | Yes | ₹8.67 | Verified |
| NAGAFERT | No | Yes | — | No exact NSE equity token found in instrument master for NAGAFERT |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
