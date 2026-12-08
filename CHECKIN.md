# Paper trader — ChatGPT check-in

> PAPER TRADING ONLY. No Coinbase account connected. No real orders.

Last market check: **09 Dec 2026 09:19 AM AEST**. If this time is not recent, the runner may be paused or failing — **do not present stale data as live**.

**Status:** ACTIVE (from 13 Nov 2026 08:59 AM AEST to 13 Dec 2026 08:59 AM AEST)  
**Last decision:** HOLD CASH: no qualifying signal with acceptable bid–ask spread

| What to report | Current simulation |
|---|---:|
| Starting balance | A$1,000.00 |
| Current estimated liquidation value | **A$939.49** |
| Net profit or loss, including estimated exit costs | **A$-60.51 (-6.05%)** |
| Simulated cash available | A$939.49 |
| Current holding | None (all cash) |
| Realised profit or loss on completed trades | A$-60.51 |
| Estimated fees paid to date | A$27.57 |
| Completed round-trip trades (winners) | 13 (1) |
| Current drawdown from recorded peak | 6.05% |
| Worst observed peak-to-trough drawdown | 6.05% |
| Current portfolio exposure | 0.00% |
| Estimated risk limit per new trade, not guaranteed | 1.00% |
| Closed-trade win rate | 7.7% |
| Net mean per completed trade | A$-4.65 |
| Fees + bid–ask effects + extra slippage estimate | A$32.80 |
| BTC passive reference liquidation | A$680.20 |
| Desired monthly net profit (not guaranteed) | A$50 to A$100 |

## Regional market-clock context

**Current stock-hours proxy:** Outside stock-hour windows. Tokyo Wed 08:19 JST, London Tue 23:19 GMT, New York Tue 18:19 EST.  
**Weekend by UTC:** No. Stock markets have holidays and closures; the agent does not check those calendars. **Crypto is open 24/7**. This context does not trigger a purchase or promise better results.

| Entry window | Completed trades | Net profit/loss |
|---|---:|---:|
| London hours | 3 | A$-19.02 |
| Outside stock-hour windows | 8 | A$-33.07 |
| Tokyo hours | 2 | A$-8.42 |

## Latest recorded trade signals

Signals were last recorded: **09 Dec 2026 09:19 AM AEST**.

| Permitted coin | Entry status | Signal score | RSI(14) | 24-hour momentum | Same-hour relative volume |
|---|---|---:|---:|---:|---:|
| BTC-USD | No signal | -100.00 | 44.7 | -0.64% | 0.27× |
| LTC-USD | No signal | -100.00 | 34.6 | +0.37% | 0.44× |
| ADA-USD | No signal | -100.00 | 39.8 | -1.37% | 0.23× |

## Most recent transactions

| Brisbane time | Action | Closed net P/L | Estimated fee | Explanation |
|---|---|---:|---:|---|
| 09 Dec 2026 02:26 AM AEST | SELL BTC-USD | A$-7.76 | A$1.01 | Trend reversal |
| 08 Dec 2026 10:24 PM AEST | BUY BTC-USD | Position opened | A$1.05 | Best of three momentum signals; score 1.73; Too little closed-trade evidence to adapt |
| 08 Dec 2026 10:11 AM AEST | SELL ADA-USD | A$3.33 | A$1.04 | Trend reversal |
| 06 Dec 2026 09:07 PM AEST | BUY ADA-USD | Position opened | A$1.01 | Best of three momentum signals; score 1.59; Too little closed-trade evidence to adapt |
| 02 Dec 2026 10:55 AM AEST | SELL ADA-USD | A$-2.66 | A$1.04 | Trend reversal |
| 01 Dec 2026 10:06 AM AEST | BUY ADA-USD | Position opened | A$1.05 | Best of three momentum signals; score 2.46; Too little closed-trade evidence to adapt |
| 30 Nov 2026 07:44 PM AEST | SELL BTC-USD | A$-6.00 | A$1.03 | Trend reversal |
| 30 Nov 2026 01:21 PM AEST | BUY BTC-USD | Position opened | A$1.05 | Best of three momentum signals; score 1.60; Too little closed-trade evidence to adapt |
| 30 Nov 2026 09:03 AM AEST | SELL LTC-USD | A$-6.06 | A$1.03 | Trend reversal |
| 30 Nov 2026 03:05 AM AEST | BUY LTC-USD | Position opened | A$1.06 | Best of three momentum signals; score 0.90; Too little closed-trade evidence to adapt |

## How to interpret

- Prices are from public Coinbase BTC-USD, LTC-USD and ADA-USD markets; AUD is a reference conversion.
- Net liquidation value includes a hypothetical fee and slippage if the current holding were sold now.
- Bid–ask spreads are incorporated in simulated fills and liquidation values; coin entries are avoided above a 0.50% quoted spread.
- The rules automatically decide when to hold cash, buy, sell or pause. Trading more frequently is not necessarily better.
- To reduce overtrading, entries are limited to 2 per rolling 24 hours. Sudden one-hour moves above 2.5% block new entries; this is a cautious anti-chasing filter, not a proven predictive signal.
- The volume indicator is adjusted for recurring UTC-hour patterns in available candle history; it does not assume New York, London or Tokyo hours are automatically profitable.
- Costs assume 0.60% fee and 0.10% slippage **per side**; actual account-specific charges can differ.
- Strategy settings are frozen when the experiment starts. Mid-test config edits are rejected so comparisons cannot be quietly tuned after the fact.
- Trading is simulated, signals are experimental, and 30 days does not prove consistent profitability.
- If you ask ChatGPT for a check-in, provide the *public repository URL* once, then ask it to read `CHECKIN.md` or `data/checkin.json`. ChatGPT reads reports on request; this chat itself does not continuously run or watch the trader.
