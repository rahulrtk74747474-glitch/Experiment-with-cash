# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-25
- **Last attempted price check:** 2026-12-25T22:54:04.047094+05:30
- **Prices independently verified:** 0/28
- **Prices missing:** 28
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
| TURTLEMINT | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| PPL | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| COFFEEDAY | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| DBEIL | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| UPL | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| ARVINDFASN | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| SAKUMA | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| ESSARSHPNG | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| PASHUPATI | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| DREAMFOLKS | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| PARSVNATH | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| AVONMORE | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| ORIENTALTL | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| OSIAHYPER | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| GVKPIL | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| FINCABLES | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| REPL | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| MEIL | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| IMPEXFERRO | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| BHAGYANGR | Yes | No | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| V2RETAIL | No | Yes | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| RAJVIR | No | Yes | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| SETUINFRA | No | Yes | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| FCONSUMER | No | Yes | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| DIL | No | Yes | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| MORARJEE | No | Yes | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| GENSOL | No | Yes | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |
| NAGAFERT | No | Yes | — | Angel One connection failed; check secrets, network/IP permission or SmartAPI service |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
