# Experiment with Cash — Latest Dashboard

**This dashboard works on GitHub without GitHub Pages.** This is paper trading only.

## Price-update status

- **Angel One observed NSE session:** 2026-11-30
- **Last attempted price check:** 2026-12-01T05:51:06.176687+05:30
- **Prices independently verified:** 12/16
- **Prices missing:** 4
- **Last successfully processed trade session:** 2026-10-14T02:00:59.959625+05:30
- **Trade-processing status:** outside_market_window

**Important:** The verified close is from Angel One. A missing price stays missing; previous trade prices are NOT marked as current. Total equity and P&L below are from the last *fully processed* session and may be stale.

## Open simulated holdings — last verified NSE close

| Stock | Qty | Buy ₹ | Verified Angel close ₹ | Close date | Verified unrealised ₹ | Status |
| --- | ---: | ---: | ---: | --- | ---: | --- |
| DIL | 7692 | ₹0.65 | — | — | — | **Price unavailable — previous quote stale** |
| FCONSUMER | 22727 | ₹0.22 | — | — | — | **Price unavailable — previous quote stale** |
| GENSOL | 516 | ₹9.68 | ₹9.34 | 2026-11-30 | ₹-175.44 | Verified |
| MORARJEE | 734 | ₹6.81 | ₹5.94 | 2026-11-30 | ₹-638.58 | Verified |
| NAGAFERT | 3267 | ₹1.53 | ₹1.45 | 2026-11-30 | ₹-261.36 | Verified |
| RAJVIR | 959 | ₹5.21 | — | — | — | **Price unavailable — previous quote stale** |
| SETUINFRA | 11363 | ₹0.44 | — | — | — | **Price unavailable — previous quote stale** |
| V2RETAIL | 33 | ₹151.45 | ₹145.05 | 2026-11-30 | ₹-211.20 | Verified |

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
| CRISIL | Yes | No | ₹3,925.40 | Verified |
| ICDSLTD | Yes | No | ₹40.08 | Verified |
| DSFCL | Yes | No | ₹22.64 | Verified |
| GRMOVER | Yes | No | ₹75.58 | Verified |
| OSIAHYPER | Yes | No | ₹1.60 | Verified |
| VALIANTLAB | Yes | No | ₹84.73 | Verified |
| OSWALAGRO | Yes | No | ₹30.23 | Verified |
| CEREBRAINT | Yes | No | ₹1.85 | Verified |
| RAJVIR | Yes | Yes | — | Expected exactly one valid NSE ONE_DAY bar for RAJVIR on 2026-11-30; got 0 |
| V2RETAIL | No | Yes | ₹145.05 | Verified |
| SETUINFRA | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for SETUINFRA on 2026-11-30; got 0 |
| FCONSUMER | No | Yes | — | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | Expected exactly one valid NSE ONE_DAY bar for DIL on 2026-11-30; got 0 |
| MORARJEE | No | Yes | ₹5.94 | Verified |
| GENSOL | No | Yes | ₹9.34 | Verified |
| NAGAFERT | No | Yes | ₹1.45 | Verified |

---
[Verified price audit](PRICE_CHECK.md) · [Latest scanner](SCANNER_SYMBOLS.md) · [Trade history](TRADE_HISTORY.md) · [GitHub Actions](../../actions) · [Graphical dashboard setup](README.md)
