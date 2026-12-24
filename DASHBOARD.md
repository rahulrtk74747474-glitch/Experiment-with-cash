# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-24
- **Last attempted price check:** 2026-12-24T22:52:17.159850+05:30
- **Prices independently verified:** 22/28
- **Prices missing:** 6
- **Last successfully processed trade session:** 2026-10-14T02:00:59.959625+05:30
- **Trade-processing status:** outside_market_window

**Important:** The verified close is from Angel One. A missing price stays missing; previous trade prices are NOT marked as current. Total equity and P&L below are from the last *fully processed* session and may be stale.

## Open simulated holdings — last verified NSE close

| Stock | Qty | Buy ₹ | Verified Angel close ₹ | Close date | Verified unrealised ₹ | Status |
| --- | ---: | ---: | ---: | --- | ---: | --- |
| DIL | 7692 | ₹0.65 | — | — | — | **Price unavailable — previous quote stale** |
| FCONSUMER | 22727 | ₹0.22 | — | — | — | **Price unavailable — previous quote stale** |
| GENSOL | 516 | ₹9.68 | ₹8.84 | 2026-12-24 | ₹-433.44 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹4.30 | 2026-12-24 | ₹-1,842.34 | Verified |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹123.76 | 2026-12-24 | ₹-913.77 | Verified |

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
| TURTLEMINT | Yes | No | ₹54.50 | Verified |
| PPL | Yes | No | ₹191.00 | Verified |
| COFFEEDAY | Yes | No | ₹25.87 | Verified |
| DBEIL | Yes | No | ₹4.93 | Verified |
| UPL | Yes | No | ₹484.10 | Verified |
| ARVINDFASN | Yes | No | ₹303.20 | Verified |
| SAKUMA | Yes | No | ₹1.58 | Verified |
| ESSARSHPNG | Yes | No | ₹14.60 | Verified |
| PASHUPATI | Yes | No | ₹14.33 | Verified |
| DREAMFOLKS | Yes | No | ₹54.67 | Verified |
| PARSVNATH | Yes | No | ₹1.90 | Verified |
| AVONMORE | Yes | No | ₹8.74 | Verified |
| ORIENTALTL | Yes | No | ₹3.68 | Verified |
| OSIAHYPER | Yes | No | ₹1.20 | Verified |
| GVKPIL | Yes | No | ₹1.77 | Verified |
| FINCABLES | Yes | No | ₹1,000.70 | Verified |
| REPL | Yes | No | ₹40.75 | Verified |
| MEIL | Yes | No | ₹212.50 | Verified |
| IMPEXFERRO | Yes | No | — | Expected exactly one valid NSE ONE_DAY bar for IMPEXFERRO on 2026-12-24; got 0 |
| BHAGYANGR | Yes | No | ₹53.33 | Verified |
| V2RETAIL | No | Yes | ₹123.76 | Verified |
| RAJVIR | No | Yes | — | No exact NSE equity token found in instrument master for RAJVIR |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-12-24; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for DIL on 2026-12-24; got 0 |
| MORARJEE | No | Yes | ₹4.30 | Verified |
| GENSOL | No | Yes | ₹8.84 | Verified |
| NAGAFERT | No | Yes | — | No exact NSE equity token found in instrument master for NAGAFERT |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
