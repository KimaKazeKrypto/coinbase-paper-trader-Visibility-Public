# Paper trader — ChatGPT check-in

> PAPER TRADING ONLY. No Coinbase account connected. No real orders.

Last market check: **11 Dec 2026 01:06 AM AEST**. If this time is not recent, the runner may be paused or failing — **do not present stale data as live**.

**Status:** ACTIVE (from 13 Nov 2026 08:59 AM AEST to 13 Dec 2026 08:59 AM AEST)  
**Last decision:** SELL ADA: Trend reversal; compare all three next hour

| What to report | Current simulation |
|---|---:|
| Starting balance | A$1,000.00 |
| Current estimated liquidation value | **A$932.48** |
| Net profit or loss, including estimated exit costs | **A$-67.52 (-6.75%)** |
| Simulated cash available | A$932.48 |
| Current holding | None (all cash) |
| Realised profit or loss on completed trades | A$-67.52 |
| Estimated fees paid to date | A$31.45 |
| Completed round-trip trades (winners) | 15 (1) |
| Current drawdown from recorded peak | 6.75% |
| Worst observed peak-to-trough drawdown | 6.75% |
| Current portfolio exposure | 0.00% |
| Estimated risk limit per new trade, not guaranteed | 1.00% |
| Closed-trade win rate | 6.7% |
| Net mean per completed trade | A$-4.50 |
| Fees + bid–ask effects + extra slippage estimate | A$37.46 |
| BTC passive reference liquidation | A$679.47 |
| Desired monthly net profit (not guaranteed) | A$50 to A$100 |

## Regional market-clock context

**Current stock-hours proxy:** London–New York overlap. Tokyo Fri 00:06 JST, London Thu 15:06 GMT, New York Thu 10:06 EST.  
**Weekend by UTC:** No. Stock markets have holidays and closures; the agent does not check those calendars. **Crypto is open 24/7**. This context does not trigger a purchase or promise better results.

| Entry window | Completed trades | Net profit/loss |
|---|---:|---:|
| London hours | 5 | A$-26.04 |
| Outside stock-hour windows | 8 | A$-33.07 |
| Tokyo hours | 2 | A$-8.42 |

## Latest recorded trade signals

Signals were last recorded: **11 Dec 2026 01:06 AM AEST**.

| Permitted coin | Entry status | Signal score | RSI(14) | 24-hour momentum | Same-hour relative volume |
|---|---|---:|---:|---:|---:|
| BTC-USD | No signal | -100.00 | 23.7 | -5.37% | 0.58× |
| LTC-USD | No signal | -100.00 | 50.5 | -2.32% | 0.78× |
| ADA-USD | No signal | -100.00 | 45.1 | -3.34% | 1.11× |

## Most recent transactions

| Brisbane time | Action | Closed net P/L | Estimated fee | Explanation |
|---|---|---:|---:|---|
| 11 Dec 2026 01:06 AM AEST | SELL ADA-USD | A$-5.52 | A$0.89 | Trend reversal |
| 10 Dec 2026 06:24 PM AEST | BUY ADA-USD | Position opened | A$0.91 | Best of three momentum signals; score 1.91; Risk reduced: 6 recent ADA-USD outcomes, 17% profitable |
| 10 Dec 2026 01:58 PM AEST | SELL BTC-USD | A$-1.49 | A$1.04 | Trailing stop |
| 09 Dec 2026 09:55 PM AEST | BUY BTC-USD | Position opened | A$1.04 | Best of three momentum signals; score 3.11; Too little closed-trade evidence to adapt |
| 09 Dec 2026 02:26 AM AEST | SELL BTC-USD | A$-7.76 | A$1.01 | Trend reversal |
| 08 Dec 2026 10:24 PM AEST | BUY BTC-USD | Position opened | A$1.05 | Best of three momentum signals; score 1.73; Too little closed-trade evidence to adapt |
| 08 Dec 2026 10:11 AM AEST | SELL ADA-USD | A$3.33 | A$1.04 | Trend reversal |
| 06 Dec 2026 09:07 PM AEST | BUY ADA-USD | Position opened | A$1.01 | Best of three momentum signals; score 1.59; Too little closed-trade evidence to adapt |
| 02 Dec 2026 10:55 AM AEST | SELL ADA-USD | A$-2.66 | A$1.04 | Trend reversal |
| 01 Dec 2026 10:06 AM AEST | BUY ADA-USD | Position opened | A$1.05 | Best of three momentum signals; score 2.46; Too little closed-trade evidence to adapt |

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
