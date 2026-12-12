# BTC–LTC–ADA 30-day paper trading experiment

**SIMULATION ONLY. NO REAL ORDERS.**

Status: **FINISHED**  
Started: 13 Nov 2026 08:59 AM AEST  
Ends: 13 Dec 2026 08:59 AM AEST  
Last checked: 13 Dec 2026 09:17 AM AEST  
Decision: **FINISHED: final paper portfolio recorded**

## Account (Australian dollars)

| Metric | Value |
|---|---:|
| Starting funds | A$1,000.00 |
| Simulated available cash | A$936.70 |
| Single current position | None (all cash) |
| **Estimated liquidation balance** | **A$936.70** |
| **Profit/loss to date** | **A$-63.30 (-6.33%)** |
| Estimated fees paid | A$37.73 |
| Completed trades | 18 (2 winners) |
| Target range, not a guarantee | A$1,050–A$1,100 |
| Max observed drawdown | 7.12% |
| Current account exposure | 0.00% |
| Per-new-trade loss budget (estimated, not guaranteed) | 1.00% |
| Closed-trade win rate | 11.1 |
| Mean profit per closed trade | A$-3.52 |
| Estimated fees + quoted spread + extra slippage | A$45.17 |
| Passive BTC reference liquidation | A$684.92 |

## Market-session context (clock-time proxies only)

Current approximation: **Outside stock-hour windows**, Brisbane time **13 Dec 2026 09:17 AM AEST**.  
Tokyo: Sun 08:17 JST · London: Sat 23:17 GMT · New York: Sat 18:17 EST.

| Entry-window label | Closed trades | Net P/L | Win rate |
|---|---:|---:|---:|
| London hours | 5 | A$-26.04 | 0.0% |
| New York hours | 1 | A$8.90 | 100.0% |
| Outside stock-hour windows | 10 | A$-37.74 | 10.0% |
| Tokyo hours | 2 | A$-8.42 | 0.0% |

**Important:** Time windows describe typical stock trading hours, not crypto exchange opening times. Public holidays are not checked. Small sample sizes do not establish that any window is profitable. Same-hour volume comparisons remove some predictable daily volume seasonality; the agent does **not** auto-buy just because a session is open.

## Public market prices used (USD source, AUD reference conversion)

- BTC-USD: Coinbase US$47,457.26000, indicative A$72,637.92 per coin; bid–ask spread 0.000%
- LTC-USD: Coinbase US$39.66800, indicative A$60.72 per coin; bid–ask spread 0.068%
- ADA-USD: Coinbase US$0.12319, indicative A$0.19 per coin; bid–ask spread 0.024%

Reference AUD/USD: **0.653340** dated 2026-12-11. Prices are indicative **converted proxies**, not guaranteed Coinbase AUD execution prices.

## Simulated trade ledger (last 40 events)

| Brisbane time | Side | Pair | Units | Simulated price (A$) | Estimated fee | Closed profit/loss | Decision reason |
|---|---|---|---:|---:|---:|---:|---|
| 13 Dec 2026 09:17 AM AEST | SELL | LTC-USD | 2.86865988 | A$60.61 | A$1.04 | A$-0.77 | 30-day simulation ended; closing paper position |
| 13 Dec 2026 02:25 AM AEST | BUY | LTC-USD | 2.86865988 | A$60.16 | A$1.04 | — | Best of three momentum signals; score 4.21; Too little closed-trade evidence to adapt |
| 12 Dec 2026 06:55 PM AEST | SELL | LTC-USD | 2.91993838 | A$58.72 | A$1.03 | A$-3.90 | Trend reversal |
| 12 Dec 2026 08:25 AM AEST | BUY | LTC-USD | 2.91993838 | A$59.35 | A$1.04 | — | Best of three momentum signals; score 10.12; Too little closed-trade evidence to adapt |
| 12 Dec 2026 02:50 AM AEST | SELL | LTC-USD | 3.10753484 | A$58.78 | A$1.10 | A$8.90 | Take profit |
| 11 Dec 2026 06:41 AM AEST | BUY | LTC-USD | 3.10753484 | A$55.24 | A$1.03 | — | Best of three momentum signals; score 1.06; Too little closed-trade evidence to adapt |
| 11 Dec 2026 01:06 AM AEST | SELL | ADA-USD | 768.14141745 | A$0.19 | A$0.89 | A$-5.52 | Trend reversal |
| 10 Dec 2026 06:24 PM AEST | BUY | ADA-USD | 768.14141745 | A$0.20 | A$0.91 | — | Best of three momentum signals; score 1.91; Risk reduced: 6 recent ADA-USD outcomes, 17% profitable |
| 10 Dec 2026 01:58 PM AEST | SELL | BTC-USD | 0.00234253 | A$74,077.75 | A$1.04 | A$-1.49 | Trailing stop |
| 09 Dec 2026 09:55 PM AEST | BUY | BTC-USD | 0.00234253 | A$73,827.12 | A$1.04 | — | Best of three momentum signals; score 3.11; Too little closed-trade evidence to adapt |
| 09 Dec 2026 02:26 AM AEST | SELL | BTC-USD | 0.00239741 | A$70,355.06 | A$1.01 | A$-7.76 | Trend reversal |
| 08 Dec 2026 10:24 PM AEST | BUY | BTC-USD | 0.00239741 | A$72,732.73 | A$1.05 | — | Best of three momentum signals; score 1.73; Too little closed-trade evidence to adapt |
| 08 Dec 2026 10:11 AM AEST | SELL | ADA-USD | 886.87079166 | A$0.20 | A$1.04 | A$3.33 | Trend reversal |
| 06 Dec 2026 09:07 PM AEST | BUY | ADA-USD | 886.87079166 | A$0.19 | A$1.01 | — | Best of three momentum signals; score 1.59; Too little closed-trade evidence to adapt |
| 02 Dec 2026 10:55 AM AEST | SELL | ADA-USD | 782.24004803 | A$0.22 | A$1.04 | A$-2.66 | Trend reversal |
| 01 Dec 2026 10:06 AM AEST | BUY | ADA-USD | 782.24004803 | A$0.22 | A$1.05 | — | Best of three momentum signals; score 2.46; Too little closed-trade evidence to adapt |
| 30 Nov 2026 07:44 PM AEST | SELL | BTC-USD | 0.00193335 | A$88,672.34 | A$1.03 | A$-6.00 | Trend reversal |
| 30 Nov 2026 01:21 PM AEST | BUY | BTC-USD | 0.00193335 | A$90,697.41 | A$1.05 | — | Best of three momentum signals; score 1.60; Too little closed-trade evidence to adapt |
| 30 Nov 2026 09:03 AM AEST | SELL | LTC-USD | 2.66415363 | A$64.75 | A$1.03 | A$-6.06 | Trend reversal |
| 30 Nov 2026 03:05 AM AEST | BUY | LTC-USD | 2.66415363 | A$66.24 | A$1.06 | — | Best of three momentum signals; score 0.90; Too little closed-trade evidence to adapt |
| 28 Nov 2026 09:05 PM AEST | SELL | LTC-USD | 2.66460686 | A$65.75 | A$1.05 | A$-4.16 | Trend reversal |
| 28 Nov 2026 07:17 AM AEST | BUY | LTC-USD | 2.66460686 | A$66.51 | A$1.06 | — | Best of three momentum signals; score 1.05; Too little closed-trade evidence to adapt |
| 28 Nov 2026 01:15 AM AEST | SELL | ADA-USD | 794.93226529 | A$0.22 | A$1.06 | A$-4.27 | Trailing stop |
| 26 Nov 2026 07:14 AM AEST | BUY | ADA-USD | 794.93226529 | A$0.22 | A$1.07 | — | Best of three momentum signals; score 1.83; Too little closed-trade evidence to adapt |
| 24 Nov 2026 01:08 PM AEST | SELL | BTC-USD | 0.00196042 | A$90,022.93 | A$1.06 | A$-4.49 | Trailing stop |
| 22 Nov 2026 08:01 PM AEST | BUY | BTC-USD | 0.00196042 | A$91,228.12 | A$1.07 | — | Best of three momentum signals; score 3.57; Too little closed-trade evidence to adapt |
| 22 Nov 2026 02:12 PM AEST | SELL | ADA-USD | 827.49676957 | A$0.21 | A$1.06 | A$-6.04 | Trend reversal |
| 22 Nov 2026 07:56 AM AEST | BUY | ADA-USD | 827.49676957 | A$0.22 | A$1.08 | — | Best of three momentum signals; score 2.85; Too little closed-trade evidence to adapt |
| 20 Nov 2026 02:19 AM AEST | SELL | LTC-USD | 2.73420510 | A$64.55 | A$1.06 | A$-6.86 | Trend reversal |
| 19 Nov 2026 07:24 PM AEST | BUY | LTC-USD | 2.73420510 | A$66.28 | A$1.09 | — | Best of three momentum signals; score 1.24; Too little closed-trade evidence to adapt |
| 19 Nov 2026 01:14 AM AEST | SELL | ADA-USD | 790.80395288 | A$0.23 | A$1.07 | A$-5.76 | Trend reversal |
| 18 Nov 2026 10:02 AM AEST | BUY | ADA-USD | 790.80395288 | A$0.23 | A$1.09 | — | Best of three momentum signals; score 1.81; Too little closed-trade evidence to adapt |
| 18 Nov 2026 03:22 AM AEST | SELL | ADA-USD | 800.88264197 | A$0.23 | A$1.09 | A$-4.40 | Trend reversal |
| 17 Nov 2026 10:03 PM AEST | BUY | ADA-USD | 800.88264197 | A$0.23 | A$1.10 | — | Best of three momentum signals; score 1.26; Too little closed-trade evidence to adapt |
| 17 Nov 2026 01:03 PM AEST | SELL | BTC-USD | 0.00189884 | A$95,268.03 | A$1.09 | A$-5.37 | Trend reversal |
| 17 Nov 2026 08:03 AM AEST | BUY | BTC-USD | 0.00189884 | A$96,944.00 | A$1.10 | — | Best of three momentum signals; score 0.98; Too little closed-trade evidence to adapt |

## Important methodology and limitations

- Whitelist: BTC-USD, LTC-USD, ADA-USD only. One position at a time, maximum 35% exposure; risk-sized new entries target at most 1.0% of account equity lost at the modeled stop **under assumed costs and continuous prices, not guaranteed**.
- Signals: aligned, continuous, CLOSED hourly candles, EMA(9/26), RSI(14), 24-hour change, same-UTC-hour volume, volatility. A sudden >2.5% one-hour movement blocks entries, and spread >0.50% blocks that coin's entries.
- Maximum 2 fresh buys in any rolling 24-hour period; no forced trades to meet a profit goal. A config fingerprint prevents mid-test tuning to flatter the results.
- Adaptation: trade outcome history may **reduce** future position size. This is rules-based adaptive sizing, **not** a trained machine-learning model.
- Simulated fills reference the more conservative of the last-price ticker and quoted best **ask** on buys or **bid** on sells, plus estimated taker fee 0.60% and additional slippage 0.10% **per side**. Quote depth, latency and FX execution costs remain unmodeled.
- No transactions, deposits, API keys, or withdrawal rights are used; data only. No tax, FX execution costs, latency or overnight financing modeled.
- Skips trades when public prices are stale. One 30-day test cannot establish reliable monthly returns. A$50–A$100 is only the evaluation target; losing money is possible.
