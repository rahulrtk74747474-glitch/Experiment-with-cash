# NSE daily close verification — Angel One SmartAPI only

[Active Trades](ACTIVE_TRADES.md) · [Chartink Scanner](SCANNER_SYMBOLS.md) · [Workflow](.github/workflows/vertex-paper-trading.yml)

**NSE session:** 2026-12-10  
**Checked at (IST):** 11 Dec 2026 09:51 AM  
**Status:** partial  
**Verified:** 4/13  

Chartink supplies stock symbols only. Prices below are Angel One daily candle closes, not an assumption that an order executed at that exact price.

| Symbol | Scanner? | Held? | Angel daily close ₹ | Candle date/time | Status | Error |
| --- | :---: | :---: | ---: | --- | --- | --- |
| MUTHOOTMF | Yes | No | 149.1 | 2026-12-10T00:00:00+05:30 | verified | — |
| HOMEFIRST | Yes | No | 917.15 | 2026-12-10T00:00:00+05:30 | verified | — |
| INDIACEM | Yes | No | — | — | missing | Angel One daily close request failed for INDIACEM |
| SECURKLOUD | Yes | No | — | — | missing | Angel One NSE ONE_DAY request rejected for SECURKLOUD |
| OSIAHYPER | Yes | No | 1.4 | 2026-12-10T00:00:00+05:30 | verified | — |
| V2RETAIL | No | Yes | 143.6 | 2026-12-10T00:00:00+05:30 | verified | — |
| RAJVIR | No | Yes | — | — | missing | No exact NSE equity token found in instrument master for RAJVIR |
| SETUINFRA | No | Yes | — | — | missing | Angel One daily close request failed for SETUINFRA |
| FCONSUMER | No | Yes | — | — | missing | No exact NSE equity token found in instrument master for FCONSUMER |
| DIL | No | Yes | — | — | missing | Expected exactly one valid NSE ONE_DAY bar for DIL on 2026-12-10; got 0 |
| MORARJEE | No | Yes | — | — | missing | Angel One daily close request failed for MORARJEE |
| GENSOL | No | Yes | — | — | missing | Angel One daily close request failed for GENSOL |
| NAGAFERT | No | Yes | — | — | missing | No exact NSE equity token found in instrument master for NAGAFERT |
