# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-16
- **Last attempted price check:** 2026-12-17T01:28:23.660515+05:30
- **Prices independently verified:** 13/20
- **Prices missing:** 7
- **Last successfully processed trade session:** 2026-10-14T02:00:59.959625+05:30
- **Trade-processing status:** outside_market_window

**Important:** The verified close is from Angel One. A missing price stays missing; previous trade prices are NOT marked as current. Total equity and P&L below are from the last *fully processed* session and may be stale.

## Open simulated holdings — last verified NSE close

| Stock | Qty | Buy ₹ | Verified Angel close ₹ | Close date | Verified unrealised ₹ | Status |
| --- | ---: | ---: | ---: | --- | ---: | --- |
| DIL | 7692 | ₹0.65 | — | — | — | **Price unavailable — previous quote stale** |
| FCONSUMER | 22727 | ₹0.22 | — | — | — | **Price unavailable — previous quote stale** |
| GENSOL | 516 | ₹9.68 | ₹9.19 | 2026-12-16 | ₹-252.84 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹4.92 | 2026-12-16 | ₹-1,387.26 | Verified |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹137.86 | 2026-12-16 | ₹-448.47 | Verified |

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
| APTUS | Yes | No | ₹163.63 | Verified |
| DALBHARAT | Yes | No | ₹1,358.60 | Verified |
| VMM | Yes | No | ₹78.53 | Verified |
| OSIAHYPER | Yes | No | ₹1.32 | Verified |
| UFLEX | Yes | No | ₹531.60 | Verified |
| IMPEXFERRO | Yes | No | — | Expected exactly one valid NSE ONE_DAY bar for IMPEXFERRO on 2026-12-16; got 0 |
| BHAGYANGR | Yes | No | ₹60.17 | Verified |
| BAJEL | Yes | No | ₹139.02 | Verified |
| INDIACEM | Yes | No | ₹266.25 | Verified |
| SEPC | Yes | No | ₹3.45 | Verified |
| CEREBRAINT | Yes | No | — | No exact NSE equity token found in instrument master for CEREBRAINT |
| PASHUPATI | Yes | No | ₹18.75 | Verified |
| RAJVIR | Yes | Yes | — | No exact NSE equity token found in instrument master for RAJVIR |
| V2RETAIL | No | Yes | ₹137.86 | Verified |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-12-16; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for DIL on 2026-12-16; got 0 |
| MORARJEE | No | Yes | ₹4.92 | Verified |
| GENSOL | No | Yes | ₹9.19 | Verified |
| NAGAFERT | No | Yes | — | No exact NSE equity token found in instrument master for NAGAFERT |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
