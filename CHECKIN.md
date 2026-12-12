# Paper trader — ChatGPT check-in

> PAPER TRADING ONLY. No Coinbase account connected. No real orders.

Last market check: **13 Dec 2026 02:25 AM AEST**. If this time is not recent, the runner may be paused or failing — **do not present stale data as live**.

**Status:** ACTIVE (from 13 Nov 2026 08:59 AM AEST to 13 Dec 2026 08:59 AM AEST)  
**Last decision:** BUY LTC: strongest qualifying signal (score 4.21)

| What to report | Current simulation |
|---|---:|
| Starting balance | A$1,000.00 |
| Current estimated liquidation value | **A$934.96** |
| Net profit or loss, including estimated exit costs | **A$-65.04 (-6.50%)** |
| Simulated cash available | A$763.87 |
| Current holding | 2.86865988 LTC |
| Realised profit or loss on completed trades | A$-62.52 |
| Estimated fees paid to date | A$36.68 |
| Completed round-trip trades (winners) | 17 (2) |
| Current drawdown from recorded peak | 6.50% |
| Worst observed peak-to-trough drawdown | 7.12% |
| Current portfolio exposure | 18.30% |
| Estimated risk limit per new trade, not guaranteed | 1.00% |
| Closed-trade win rate | 11.8% |
| Net mean per completed trade | A$-3.68 |
| Fees + bid–ask effects + extra slippage estimate | A$43.82 |
| BTC passive reference liquidation | A$695.21 |
| Desired monthly net profit (not guaranteed) | A$50 to A$100 |

## Regional market-clock context

**Current stock-hours proxy:** Outside stock-hour windows. Tokyo Sun 01:25 JST, London Sat 16:25 GMT, New York Sat 11:25 EST.  
**Weekend by UTC:** Yes. Stock markets have holidays and closures; the agent does not check those calendars. **Crypto is open 24/7**. This context does not trigger a purchase or promise better results.

| Entry window | Completed trades | Net profit/loss |
|---|---:|---:|
| London hours | 5 | A$-26.04 |
| New York hours | 1 | A$8.90 |
| Outside stock-hour windows | 9 | A$-36.97 |
| Tokyo hours | 2 | A$-8.42 |

## Latest recorded trade signals

Signals were last recorded: **13 Dec 2026 02:25 AM AEST**.

| Permitted coin | Entry status | Signal score | RSI(14) | 24-hour momentum | Same-hour relative volume |
|---|---|---:|---:|---:|---:|
| BTC-USD | No signal | -100.00 | 75.4 | +3.01% | 0.14× |
| LTC-USD | Qualifies | 4.21 | 67.3 | +3.00% | 0.71× |
| ADA-USD | No signal | -100.00 | 60.0 | +0.97% | 0.21× |

## Most recent transactions

| Brisbane time | Action | Closed net P/L | Estimated fee | Explanation |
|---|---|---:|---:|---|
| 13 Dec 2026 02:25 AM AEST | BUY LTC-USD | Position opened | A$1.04 | Best of three momentum signals; score 4.21; Too little closed-trade evidence to adapt |
| 12 Dec 2026 06:55 PM AEST | SELL LTC-USD | A$-3.90 | A$1.03 | Trend reversal |
| 12 Dec 2026 08:25 AM AEST | BUY LTC-USD | Position opened | A$1.04 | Best of three momentum signals; score 10.12; Too little closed-trade evidence to adapt |
| 12 Dec 2026 02:50 AM AEST | SELL LTC-USD | A$8.90 | A$1.10 | Take profit |
| 11 Dec 2026 06:41 AM AEST | BUY LTC-USD | Position opened | A$1.03 | Best of three momentum signals; score 1.06; Too little closed-trade evidence to adapt |
| 11 Dec 2026 01:06 AM AEST | SELL ADA-USD | A$-5.52 | A$0.89 | Trend reversal |
| 10 Dec 2026 06:24 PM AEST | BUY ADA-USD | Position opened | A$0.91 | Best of three momentum signals; score 1.91; Risk reduced: 6 recent ADA-USD outcomes, 17% profitable |
| 10 Dec 2026 01:58 PM AEST | SELL BTC-USD | A$-1.49 | A$1.04 | Trailing stop |
| 09 Dec 2026 09:55 PM AEST | BUY BTC-USD | Position opened | A$1.04 | Best of three momentum signals; score 3.11; Too little closed-trade evidence to adapt |
| 09 Dec 2026 02:26 AM AEST | SELL BTC-USD | A$-7.76 | A$1.01 | Trend reversal |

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
