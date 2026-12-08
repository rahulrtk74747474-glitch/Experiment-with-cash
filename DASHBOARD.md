# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-08
- **Last attempted price check:** 2026-12-09T04:07:42.605035+05:30
- **Prices independently verified:** 11/17
- **Prices missing:** 6
- **Last successfully processed trade session:** 2026-10-14T02:00:59.959625+05:30
- **Trade-processing status:** outside_market_window

**Important:** The verified close is from Angel One. A missing price stays missing; previous trade prices are NOT marked as current. Total equity and P&L below are from the last *fully processed* session and may be stale.

## Open simulated holdings — last verified NSE close

| Stock | Qty | Buy ₹ | Verified Angel close ₹ | Close date | Verified unrealised ₹ | Status |
| --- | ---: | ---: | ---: | --- | ---: | --- |
| DIL | 7692 | ₹0.65 | — | — | — | **Price unavailable — previous quote stale** |
| FCONSUMER | 22727 | ₹0.22 | — | — | — | **Price unavailable — previous quote stale** |
| GENSOL | 516 | ₹9.68 | ₹9.16 | 2026-12-08 | ₹-268.32 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹6.18 | 2026-12-08 | ₹-462.42 | Verified |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹144.89 | 2026-12-08 | ₹-216.48 | Verified |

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
| TMB | Yes | No | ₹752.15 | Verified |
| IIFL | Yes | No | ₹533.55 | Verified |
| OSIAHYPER | Yes | No | ₹1.44 | Verified |
| INTERARCH | Yes | No | ₹298.25 | Verified |
| IMPEXFERRO | Yes | No | ₹5.15 | Verified |
| BHAGYANGR | Yes | No | ₹67.89 | Verified |
| AGASTYAEN | Yes | No | ₹38.42 | Verified |
| SECURKLOUD | Yes | No | ₹9.75 | Verified |
| CEREBRAINT | Yes | No | — | No exact NSE equity token found in instrument master for CEREBRAINT |
| RAJVIR | Yes | Yes | — | No exact NSE equity token found in instrument master for RAJVIR |
| V2RETAIL | No | Yes | ₹144.89 | Verified |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-12-08; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | No exact NSE equity token found in instrument master for DIL |
| MORARJEE | No | Yes | ₹6.18 | Verified |
| GENSOL | No | Yes | ₹9.16 | Verified |
| NAGAFERT | No | Yes | — | No exact NSE equity token found in instrument master for NAGAFERT |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
