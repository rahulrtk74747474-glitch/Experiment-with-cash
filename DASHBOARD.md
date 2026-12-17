# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-12-17
- **Last attempted price check:** 2026-12-17T22:42:15.426280+05:30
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
| GENSOL | 516 | ₹9.68 | ₹9.01 | 2026-12-17 | ₹-345.72 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹4.79 | 2026-12-17 | ₹-1,482.68 | Verified |
| NAGAFERT | 3267 | ₹1.53 | — | — | — | **Price unavailable — previous quote stale** |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹133.11 | 2026-12-17 | ₹-605.22 | Verified |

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
| UFLEX | Yes | No | ₹530.55 | Verified |
| MUTHOOTMF | Yes | No | ₹145.64 | Verified |
| CONFIPET | Yes | No | ₹56.97 | Verified |
| DBEIL | Yes | No | ₹5.26 | Verified |
| APTECHT | Yes | No | ₹70.30 | Verified |
| INDIACEM | Yes | No | ₹263.25 | Verified |
| OSIAHYPER | Yes | No | ₹1.30 | Verified |
| ADANIGREEN | Yes | No | ₹1,112.80 | Verified |
| IMPEXFERRO | Yes | No | ₹4.68 | Verified |
| BHAGYANGR | Yes | No | ₹58.97 | Verified |
| DALBHARAT | Yes | No | ₹1,331.20 | Verified |
| CEREBRAINT | Yes | No | — | No exact NSE equity token found in instrument master for CEREBRAINT |
| SEPC | Yes | No | ₹3.28 | Verified |
| PASHUPATI | Yes | No | ₹17.82 | Verified |
| RAJVIR | Yes | Yes | — | No exact NSE equity token found in instrument master for RAJVIR |
| SUVIDHAA | Yes | No | ₹0.97 | Verified |
| V2RETAIL | No | Yes | ₹133.11 | Verified |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-12-17; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for DIL on 2026-12-17; got 0 |
| MORARJEE | No | Yes | ₹4.79 | Verified |
| GENSOL | No | Yes | ₹9.01 | Verified |
| NAGAFERT | No | Yes | — | No exact NSE equity token found in instrument master for NAGAFERT |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
