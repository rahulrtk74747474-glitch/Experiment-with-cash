# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-15
- **Last attempted price check:** 2026-12-16T10:22:14.129043+05:30
- **Prices independently verified:** 1/18
- **Prices missing:** 17
- **Last successfully processed trade session:** 2026-10-14T02:00:59.959625+05:30
- **Trade-processing status:** outside_market_window

**Important:** The verified close is from Angel One. A missing price stays missing; previous trade prices are NOT marked as current. Total equity and P&L below are from the last *fully processed* session and may be stale.

## Open simulated holdings — last verified NSE close

| Stock | Qty | Buy ₹ | Verified Angel close ₹ | Close date | Verified unrealised ₹ | Status |
| --- | ---: | ---: | ---: | --- | ---: | --- |
| DIL | 7692 | ₹0.65 | — | — | — | **Price unavailable — previous quote stale** |
| FCONSUMER | 22727 | ₹0.22 | — | — | — | **Price unavailable — previous quote stale** |
| GENSOL | 516 | ₹9.68 | — | — | — | **Price unavailable — previous quote stale** |
| MORARJEE | 734 | ₹6.81 | — | — | — | **Price unavailable — previous quote stale** |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | — | — | — | **Price unavailable — previous quote stale** |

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
| INDIACEM | Yes | No | — | Angel One daily close request failed for INDIACEM |
| VMM | Yes | No | — | Angel One daily close request failed for VMM |
| APTUS | Yes | No | — | Angel One daily close request failed for APTUS |
| DALBHARAT | Yes | No | — | Angel One daily close request failed for DALBHARAT |
| TVSHLTD | Yes | No | ₹12,012.00 | Verified |
| DBEIL | Yes | No | — | Angel One daily close request failed for DBEIL |
| UFLEX | Yes | No | — | Angel One daily close request failed for UFLEX |
| OSIAHYPER | Yes | No | — | Angel One daily close request failed for OSIAHYPER |
| BAJEL | Yes | No | — | Angel One daily close request failed for BAJEL |
| PASHUPATI | Yes | No | — | Angel One daily close request failed for PASHUPATI |
| V2RETAIL | No | Yes | — | Angel One daily close request failed for V2RETAIL |
| RAJVIR | No | Yes | — | No exact NSE equity token found in instrument master for RAJVIR |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-12-15; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Angel One daily close request failed for DIL |
| MORARJEE | No | Yes | — | Angel One daily close request failed for MORARJEE |
| GENSOL | No | Yes | — | Angel One daily close request failed for GENSOL |
| NAGAFERT | No | Yes | — | No exact NSE equity token found in instrument master for NAGAFERT |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
