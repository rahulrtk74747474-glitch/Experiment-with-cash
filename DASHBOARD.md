# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-11
- **Last attempted price check:** 2026-12-12T10:00:29.952886+05:30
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
| GENSOL | 516 | ₹9.68 | ₹9.13 | 2026-12-11 | ₹-283.80 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹5.32 | 2026-12-11 | ₹-1,093.66 | Verified |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹140.81 | 2026-12-11 | ₹-351.12 | Verified |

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
| MUTHOOTMF | Yes | No | ₹148.63 | Verified |
| INDIACEM | Yes | No | ₹283.60 | Verified |
| OSIAHYPER | Yes | No | ₹1.38 | Verified |
| TIJARIA | Yes | No | ₹4.90 | Verified |
| IMPEXFERRO | Yes | No | ₹4.86 | Verified |
| AGASTYAEN | Yes | No | ₹36.18 | Verified |
| BHAGYANGR | Yes | No | ₹63.91 | Verified |
| CEREBRAINT | Yes | No | — | Expected exactly one valid NSE ONE_DAY bar for CEREBRAINT on 2026-12-11; got 0 |
| RAJVIR | Yes | Yes | — | Expected exactly one valid NSE ONE_DAY bar for RAJVIR on 2026-12-11; got 0 |
| SECURKLOUD | Yes | No | ₹8.02 | Verified |
| V2RETAIL | No | Yes | ₹140.81 | Verified |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-12-11; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for DIL on 2026-12-11; got 0 |
| MORARJEE | No | Yes | ₹5.32 | Verified |
| GENSOL | No | Yes | ₹9.13 | Verified |
| NAGAFERT | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for NAGAFERT on 2026-12-11; got 0 |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
