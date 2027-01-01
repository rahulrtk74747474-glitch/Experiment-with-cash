# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2027-01-01
- **Last attempted price check:** 2027-01-01T23:50:53.030434+05:30
- **Prices independently verified:** 17/23
- **Prices missing:** 6
- **Last successfully processed trade session:** 2026-10-14T02:00:59.959625+05:30
- **Trade-processing status:** outside_market_window

**Important:** The verified close is from Angel One. A missing price stays missing; previous trade prices are NOT marked as current. Total equity and P&L below are from the last *fully processed* session and may be stale.

## Open simulated holdings — last verified NSE close

| Stock | Qty | Buy ₹ | Verified Angel close ₹ | Close date | Verified unrealised ₹ | Status |
| --- | ---: | ---: | ---: | --- | ---: | --- |
| DIL | 7692 | ₹0.65 | — | — | — | **Price unavailable — previous quote stale** |
| FCONSUMER | 22727 | ₹0.22 | — | — | — | **Price unavailable — previous quote stale** |
| GENSOL | 516 | ₹9.68 | ₹8.64 | 2027-01-01 | ₹-536.64 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹4.10 | 2027-01-01 | ₹-1,989.14 | Verified |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹117.87 | 2027-01-01 | ₹-1,108.14 | Verified |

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
| AIRAN | Yes | No | ₹11.45 | Verified |
| SERVOTECH | Yes | No | ₹52.61 | Verified |
| VARDMNPOLY | Yes | No | ₹3.87 | Verified |
| BLUECHIP | Yes | No | ₹1.17 | Verified |
| PARSVNATH | Yes | No | ₹1.75 | Verified |
| HDIL | Yes | No | ₹1.57 | Verified |
| IMPEXFERRO | Yes | No | ₹4.09 | Verified |
| HAMPTON | Yes | No | ₹5.00 | Verified |
| LEXUS | Yes | No | ₹6.16 | Verified |
| MCLOUD | Yes | No | ₹14.99 | Verified |
| SUNSHINE | Yes | No | ₹231.95 | Verified |
| RATNAVEER | Yes | No | ₹205.96 | Verified |
| COMSYN | Yes | No | ₹98.47 | Verified |
| CEREBRAINT | Yes | No | — | No exact NSE equity token found in instrument master for CEREBRAINT |
| INDOTHAI | Yes | No | ₹18.86 | Verified |
| V2RETAIL | No | Yes | ₹117.87 | Verified |
| RAJVIR | No | Yes | — | No exact NSE equity token found in instrument master for RAJVIR |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2027-01-01; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for DIL on 2027-01-01; got 0 |
| MORARJEE | No | Yes | ₹4.10 | Verified |
| GENSOL | No | Yes | ₹8.64 | Verified |
| NAGAFERT | No | Yes | — | No exact NSE equity token found in instrument master for NAGAFERT |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
