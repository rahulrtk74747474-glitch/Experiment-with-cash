# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-21
- **Last attempted price check:** 2026-12-22T01:41:58.136477+05:30
- **Prices independently verified:** 16/21
- **Prices missing:** 5
- **Last successfully processed trade session:** 2026-10-14T02:00:59.959625+05:30
- **Trade-processing status:** outside_market_window

**Important:** The verified close is from Angel One. A missing price stays missing; previous trade prices are NOT marked as current. Total equity and P&L below are from the last *fully processed* session and may be stale.

## Open simulated holdings — last verified NSE close

| Stock | Qty | Buy ₹ | Verified Angel close ₹ | Close date | Verified unrealised ₹ | Status |
| --- | ---: | ---: | ---: | --- | ---: | --- |
| DIL | 7692 | ₹0.65 | — | — | — | **Price unavailable — previous quote stale** |
| FCONSUMER | 22727 | ₹0.22 | — | — | — | **Price unavailable — previous quote stale** |
| GENSOL | 516 | ₹9.68 | ₹8.76 | 2026-12-21 | ₹-474.72 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹4.74 | 2026-12-21 | ₹-1,519.38 | Verified |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹131.00 | 2026-12-21 | ₹-674.85 | Verified |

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
| 20MICRONS | Yes | No | ₹165.88 | Verified |
| BHARATCOAL | Yes | No | ₹28.24 | Verified |
| OSIAHYPER | Yes | No | ₹1.26 | Verified |
| IMPEXFERRO | Yes | No | ₹4.59 | Verified |
| BHAGYANGR | Yes | No | ₹56.65 | Verified |
| SINGERIND | Yes | No | ₹75.35 | Verified |
| SEPC | Yes | No | ₹3.18 | Verified |
| ATLANTAA | Yes | No | ₹29.86 | Verified |
| JYOTISTRUC | Yes | No | ₹9.62 | Verified |
| TRUALT | Yes | No | ₹226.35 | Verified |
| CEREBRAINT | Yes | No | ₹1.60 | Verified |
| PVP | Yes | No | ₹36.20 | Verified |
| PASHUPATI | Yes | No | ₹16.09 | Verified |
| V2RETAIL | No | Yes | ₹131.00 | Verified |
| RAJVIR | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for RAJVIR on 2026-12-21; got 0 |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-12-21; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for DIL on 2026-12-21; got 0 |
| MORARJEE | No | Yes | ₹4.74 | Verified |
| GENSOL | No | Yes | ₹8.76 | Verified |
| NAGAFERT | No | Yes | — | No exact NSE equity token found in instrument master for NAGAFERT |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
