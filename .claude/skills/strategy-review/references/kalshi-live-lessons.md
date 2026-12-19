# Lessons from other live Kalshi maker bots (reference for strategy-review)

Adapted 31 Oct 2026 from agiprolabs/claude-trading-skills (MIT, commit 981e1d7: `prediction-market-live-ops`, `prediction-market-strategy`) and tradermonty/claude-trading-skills (MIT, commit 94c5835: `drawdown-circuit-breaker`), with two corrections and fitted to this desk. Credit and licenses: see those repos.

## Live operations (each one was learned by losing money)
- **A "not found" (404) is not a cancel.** Only treat an order as gone when Kalshi says it's cancelled or the fills say so. One bot lost money in a single evening by re-placing orders it wrongly thought were dead. Check how the live bot's `reconcile()` reads order status before changing it.
- **Post-only for every maker order** (we do: `post_only: true`), so a moved book never turns our order into a taker fill at a worse price.
- **Restart only between bets.** Our desk never restarts with an order mid-send, and deploys avoid 2:45 to 3:30 PM ET.
- **A halt switch checked before every batch.** Ours: the day stop, the open cap, the win-rate brake and, since 31 Oct, the losing-streak stop (2 losses in a row = brake-size bets, 3 = paused until Ty OKs).

## Backtest honesty
- Settle every backtest bet on **Kalshi's own `result` field**, never on a price you rebuilt from a crypto feed (settlement source and timing differ).
- Use the **price at decision time** (about 3 PM ET for our 5 PM close), not prices from near the close.
- **Fees always in.** Kalshi fee per contract = ceil(0.07 × P × (1 − P) × 100) / 100 dollars, P = price in dollars. At 50c that is 1.75c, rounded up to **2c per contract** (the source wrongly said "$1.75"). Maker fees can differ by series: check the current fee schedule.
- **Concentration:** how much of the profit comes from the top 1 to 3 bets? Our pass rule already requires profit without the single best bet; also report the top-3 share.
- Write the test that would kill the strategy **before** looking at the new data.

## Sizing and streaks
- Fractional Kelly as a ceiling, not a target: full Kelly for a binary at price P with true win probability q is (q − P) / (1 − P). Bet a fraction (for example a quarter) of that at most, and never above the desk's written limits.
- Losing streaks: at an 87% win rate, 3 losses in a row somewhere in 100 bets has about a 17% chance (4 in a row about 2.4%). At 15% of the pot per bet, 3 straight losses leave about 61% of the pot, and a win-rate brake on the last 20 bets would not fire. That is why the streak stop exists.
- The source halts on a 2% daily, 5% weekly or 8% monthly loss. Those are stock-portfolio numbers; ours are limits in `.env`. Compare a strategy's worst week against them in section 4 rather than copying them.

## A correction on "makers win"
The source says makers earn positive returns. The paper it cites (Bürgi, Deng & Whelan, *Makers and Takers*, 300K+ Kalshi contracts) finds makers lose about 10% on average and takers about 32%, while higher-priced contracts earn small average profits in some ranges. That supports our side (maker orders on mid-to-high priced favorites) more than long-shot selling, but it is a reason to keep testing the price band, not proof of an edge.
