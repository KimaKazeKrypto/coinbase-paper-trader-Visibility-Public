# Paper trader — ChatGPT check-in

> PAPER TRADING ONLY. No Coinbase account connected. No real orders.

Last market check: **07 Dec 2026 09:59 AM AEST**. If this time is not recent, the runner may be paused or failing — **do not present stale data as live**.

**Status:** ACTIVE (from 13 Nov 2026 08:59 AM AEST to 13 Dec 2026 08:59 AM AEST)  
**Last decision:** HOLD ADA: risk checks passed; awaiting a new closed candle for trend signals

| What to report | Current simulation |
|---|---:|
| Starting balance | A$1,000.00 |
| Current estimated liquidation value | **A$946.96** |
| Net profit or loss, including estimated exit costs | **A$-53.04 (-5.30%)** |
| Simulated cash available | A$774.21 |
| Current holding | 886.87079166 ADA |
| Realised profit or loss on completed trades | A$-56.08 |
| Estimated fees paid to date | A$24.47 |
| Completed round-trip trades (winners) | 11 (0) |
| Current drawdown from recorded peak | 5.30% |
| Worst observed peak-to-trough drawdown | 5.94% |
| Current portfolio exposure | 18.24% |
| Estimated risk limit per new trade, not guaranteed | 1.00% |
| Closed-trade win rate | 0.0% |
| Net mean per completed trade | A$-5.10 |
| Fees + bid–ask effects + extra slippage estimate | A$29.19 |
| BTC passive reference liquidation | A$666.66 |
| Desired monthly net profit (not guaranteed) | A$50 to A$100 |

## Regional market-clock context

**Current stock-hours proxy:** Outside stock-hour windows. Tokyo Mon 08:59 JST, London Sun 23:59 GMT, New York Sun 18:59 EST.  
**Weekend by UTC:** Yes. Stock markets have holidays and closures; the agent does not check those calendars. **Crypto is open 24/7**. This context does not trigger a purchase or promise better results.

| Entry window | Completed trades | Net profit/loss |
|---|---:|---:|
| London hours | 2 | A$-11.27 |
| Outside stock-hour windows | 7 | A$-36.40 |
| Tokyo hours | 2 | A$-8.42 |

## Latest recorded trade signals

Signals were last recorded: **07 Dec 2026 09:01 AM AEST**.

| Permitted coin | Entry status | Signal score | RSI(14) | 24-hour momentum | Same-hour relative volume |
|---|---|---:|---:|---:|---:|
| BTC-USD | No signal | -100.00 | 65.3 | +6.85% | 3.51× |
| LTC-USD | Qualifies | 5.54 | 67.5 | +6.48% | 1.36× |
| ADA-USD | No signal | -100.00 | 66.8 | +5.68% | 0.66× |

## Most recent transactions

| Brisbane time | Action | Closed net P/L | Estimated fee | Explanation |
|---|---|---:|---:|---|
| 06 Dec 2026 09:07 PM AEST | BUY ADA-USD | Position opened | A$1.01 | Best of three momentum signals; score 1.59; Too little closed-trade evidence to adapt |
| 02 Dec 2026 10:55 AM AEST | SELL ADA-USD | A$-2.66 | A$1.04 | Trend reversal |
| 01 Dec 2026 10:06 AM AEST | BUY ADA-USD | Position opened | A$1.05 | Best of three momentum signals; score 2.46; Too little closed-trade evidence to adapt |
| 30 Nov 2026 07:44 PM AEST | SELL BTC-USD | A$-6.00 | A$1.03 | Trend reversal |
| 30 Nov 2026 01:21 PM AEST | BUY BTC-USD | Position opened | A$1.05 | Best of three momentum signals; score 1.60; Too little closed-trade evidence to adapt |
| 30 Nov 2026 09:03 AM AEST | SELL LTC-USD | A$-6.06 | A$1.03 | Trend reversal |
| 30 Nov 2026 03:05 AM AEST | BUY LTC-USD | Position opened | A$1.06 | Best of three momentum signals; score 0.90; Too little closed-trade evidence to adapt |
| 28 Nov 2026 09:05 PM AEST | SELL LTC-USD | A$-4.16 | A$1.05 | Trend reversal |
| 28 Nov 2026 07:17 AM AEST | BUY LTC-USD | Position opened | A$1.06 | Best of three momentum signals; score 1.05; Too little closed-trade evidence to adapt |
| 28 Nov 2026 01:15 AM AEST | SELL ADA-USD | A$-4.27 | A$1.06 | Trailing stop |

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
