# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-23
- **Last attempted price check:** 2026-12-23T23:04:57.339792+05:30
- **Prices independently verified:** 17/24
- **Prices missing:** 7
- **Last successfully processed trade session:** 2026-10-14T02:00:59.959625+05:30
- **Trade-processing status:** outside_market_window

**Important:** The verified close is from Angel One. A missing price stays missing; previous trade prices are NOT marked as current. Total equity and P&L below are from the last *fully processed* session and may be stale.

## Open simulated holdings — last verified NSE close

| Stock | Qty | Buy ₹ | Verified Angel close ₹ | Close date | Verified unrealised ₹ | Status |
| --- | ---: | ---: | ---: | --- | ---: | --- |
| DIL | 7692 | ₹0.65 | — | — | — | **Price unavailable — previous quote stale** |
| FCONSUMER | 22727 | ₹0.22 | — | — | — | **Price unavailable — previous quote stale** |
| GENSOL | 516 | ₹9.68 | ₹8.90 | 2026-12-23 | ₹-402.48 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹4.32 | 2026-12-23 | ₹-1,827.66 | Verified |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹124.60 | 2026-12-23 | ₹-886.05 | Verified |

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
| ELLEN | Yes | No | ₹245.95 | Verified |
| DREAMFOLKS | Yes | No | ₹55.17 | Verified |
| TURTLEMINT | Yes | No | ₹54.82 | Verified |
| 3IINFOLTD | Yes | No | ₹15.77 | Verified |
| SINGERIND | Yes | No | ₹75.50 | Verified |
| PARSVNATH | Yes | No | ₹1.93 | Verified |
| TERASOFT | Yes | No | ₹230.20 | Verified |
| OSIAHYPER | Yes | No | ₹1.22 | Verified |
| GVKPIL | Yes | No | ₹1.80 | Verified |
| IMPEXFERRO | Yes | No | — | Expected exactly one valid NSE ONE_DAY bar for IMPEXFERRO on 2026-12-23; got 0 |
| BHAGYANGR | Yes | No | ₹54.41 | Verified |
| DBEIL | Yes | No | ₹4.92 | Verified |
| REPL | Yes | No | ₹42.01 | Verified |
| CEREBRAINT | Yes | No | — | No exact NSE equity token found in instrument master for CEREBRAINT |
| ORIENTALTL | Yes | No | ₹3.72 | Verified |
| PASHUPATI | Yes | No | ₹14.53 | Verified |
| RAJVIR | Yes | Yes | — | No exact NSE equity token found in instrument master for RAJVIR |
| V2RETAIL | No | Yes | ₹124.60 | Verified |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-12-23; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for DIL on 2026-12-23; got 0 |
| MORARJEE | No | Yes | ₹4.32 | Verified |
| GENSOL | No | Yes | ₹8.90 | Verified |
| NAGAFERT | No | Yes | — | No exact NSE equity token found in instrument master for NAGAFERT |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
