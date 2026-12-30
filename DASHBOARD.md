# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-30
- **Last attempted price check:** 2026-12-30T23:55:22.405431+05:30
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
| GENSOL | 516 | ₹9.68 | ₹8.90 | 2026-12-30 | ₹-402.48 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹4.06 | 2026-12-30 | ₹-2,018.50 | Verified |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹108.73 | 2026-12-30 | ₹-1,409.76 | Verified |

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
| BOSCHLTD | Yes | No | ₹2,805.00 | Verified |
| UTTAMSUGAR | Yes | No | ₹334.85 | Verified |
| NAVKARCORP | Yes | No | ₹76.32 | Verified |
| JYOTISTRUC | Yes | No | ₹8.79 | Verified |
| SHK | Yes | No | ₹119.45 | Verified |
| PARSVNATH | Yes | No | ₹1.81 | Verified |
| OSIAHYPER | Yes | No | ₹1.14 | Verified |
| GVKPIL | Yes | No | ₹1.68 | Verified |
| IMPEXFERRO | Yes | No | ₹4.25 | Verified |
| SAKUMA | Yes | No | ₹1.50 | Verified |
| RAMCOCEM | Yes | No | ₹681.10 | Verified |
| RELINFRA | Yes | No | ₹50.48 | Verified |
| RUPA | Yes | No | ₹104.93 | Verified |
| AKSHOPTFBR | Yes | No | ₹5.00 | Verified |
| DWARKESH | Yes | No | ₹41.63 | Verified |
| RAJMET | Yes | No | ₹2.35 | Verified |
| TANLA | Yes | No | ₹504.00 | Verified |
| NARMADA | Yes | No | ₹6.35 | Verified |
| COFFEEDAY | Yes | No | ₹24.46 | Verified |
| GULPOLY | Yes | No | ₹132.84 | Verified |
| V2RETAIL | No | Yes | ₹108.73 | Verified |
| RAJVIR | No | Yes | — | No exact NSE equity token found in instrument master for RAJVIR |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-12-30; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for DIL on 2026-12-30; got 0 |
| MORARJEE | No | Yes | ₹4.06 | Verified |
| GENSOL | No | Yes | ₹8.90 | Verified |
| NAGAFERT | No | Yes | — | No exact NSE equity token found in instrument master for NAGAFERT |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
