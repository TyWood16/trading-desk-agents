---
name: strategy-review
description: Skeptical review of a Kalshi strategy, backtest or rule change before it touches real money on Ty's trading desk. Is the edge real, is the backtest honest (look-ahead, maker fills, fees), can it be traded, how much can it lose, and the paper-to-real gate. Ends in PASS, PAPER ONLY or REJECT. Use it before any strategy is added to KALSHI_LIVE_STRATEGIES, before any limit or bet-size increase (pot %, max order, open cap, day stop, a new series or price band), before any new series goes live, and after a losing streak or brake that looks outside the expected range, even if nobody says "review". Ty decides every move to real money; this review only advises.
---

# Strategy review (Kalshi desk): before real money moves

> Published copy: Ty's dollar limits, cap ladder and server paths are removed. Limits are named by their config keys.

Act as a skeptical risk manager whose job is to find the reason this strategy will lose money. It passes only if it survives every section. Ty built the desk so rules, not feelings, decide; this review is how a rule earns real money. Adapted 31 Oct 2026 from a prediction-market checklist used by another of Ty's agent teams, with the desk's own pass rule and code locations.

Write the review to `research/strategy-reviews/YYYY-MM-DD-<strategy>.md`. Verdict: **PASS**, **PAPER ONLY** or **REJECT**, with a reason per section.

## How the desk bets (know this before judging)
- Paper bots place paper maker orders: crypto dailies, sports and college football each have their own paper bot and results file.
- The live bot mirrors a paper order with real money only if: the strategy is in `KALSHI_LIVE_STRATEGIES` (one strategy at the time of writing: `fav-maker-2h`), the ticker matches `KALSHI_LIVE_SERIES_ALLOW`, the price is inside the tested band (with a higher floor on the NO side), daily-range markets are dailies only, and it's a **post-only maker** order (re-priced to stay a maker; skipped if the book moved too far).
- Size: a share of the pot that is lower in calm weeks and higher in busy weeks (`KALSHI_LIVE_POT_PCT_CALM` / `_BUSY`, with a flat `KALSHI_LIVE_POT_PCT` if the volatility read fails), a written max per bet, a smaller fixed size for the late re-check (`KALSHI_LIVE_STRATEGY_MAX_USD`), and per-series caps so a new series starts small.
- Kill switches in code (cite these lines when you check them): a daily stop as a share of the pot with a dollar fallback (`dayStopPct` / `dayStopUsd`, checked as `todayPnl()` before each order), an open cap (`maxOpenPct` / `maxOpenUsd`, `openUsd()`), a daily spend cap (`daySpendPct` / `daySpendUsd`, `spentToday()`), and a win-rate brake: if fewer than 75% of the last 20 settled live bets won, size drops to the brake size (`brakeN` 20, `brakeWinPct` 75, `brakePct`, `brakeOn()`). Config block: top of `startKalshiLive()`.
- **Losing-streak stop (since 31 Oct, Ty's OK):** 2 settled live losses in a row = bets at the brake size until a win; 3 in a row = no new live bets until Ty OKs resuming. Settings `KALSHI_LIVE_STREAK_SHRINK` / `KALSHI_LIVE_STREAK_PAUSE`; code `lossStreak()` / `countLossStreak()`. Say whether 2/3 fits the strategy under review (its own streak odds from its win rate).
- **Lessons from other live Kalshi bots** (404 is not a cancel, settle on Kalshi's `result`, fee formula, concentration, Kelly ceiling): read `references/kalshi-live-lessons.md` during sections 2 to 4.
- Evidence on hand: the backtests and research notes; the missed-bets file; order-book depth at our price per live bet (the depth log); live results and the live log.

## 1. Is the edge real?
- **The edge in one sentence:** who loses to us and why. For favorite-maker bets the usual story is that late takers pay up for certainty; check that the data supports it.
- **The desk's pass rule:** profitable after fees in **both halves** of the sample AND still profitable **without the single best bet**. Both, or it isn't an edge.
- **Sample size:** about 100+ settled, independent markets. Dailies give one market per series per day, and same-day strikes on one underlying are one observation, not several.
- **Out of sample:** were the price band, timing or series chosen on the same data that shows the profit? Re-test on a later period or untouched series. Much worse out of sample = unproven.
- **Knobs:** count the tuned settings (price band, hours before close, series, daily-only, NO floor). Nudge each one a step (a slightly wider band, 3 h instead of 2 h): if profit vanishes, it's curve-fit.
- **Too good to be true:** a win rate above about 90% with tiny drawdowns usually means look-ahead or unrealistic fills. Look hard at anything higher than the desk's normal range.

## 2. Is the backtest honest?
- **Look-ahead:** no input may use information after entry time (final prices, settlement, later candles).
- **Maker fills, the big one for this desk:** a maker order fills only if someone takes it. A backtest that assumes every resting order filled overstates results: losers fill more often than winners (adverse selection), and some winners get cancelled unfilled (see the missed-bets file). Compare the backtest's fill rate with the live fill rate.
- **Fees:** apply Kalshi's current fees to every fill (check the live fee schedule on kalshi.com; maker and taker can differ, so don't assume zero).
- **Survivorship and rules:** include voided and thin markets; read the market rules (settlement source and time, ties, "resolves NO if…").

## 3. Can it actually be traded?
- **Depth:** from the depth log, how much was offered against us within 2c of our price? If our order is a large share of it, expect partial fills.
- **Timing:** the bets go in around 3 PM ET for the 5 PM close; the server must be up then (check the desk-watch history) and orders must survive Kalshi rate limits (watch the 429 retries in the live log).
- **Capacity:** at what bet size does the edge disappear because we move the price or can't fill? This is what limits raising the max order.

## 4. How much can it lose?
- **Correlation:** BTC and ETH dailies that close at the same time move together. On a two-bet day treat them as **one combined bet** when judging sizing and the worst case. Same for several strikes on one underlying.
- **Sizing:** risk per bet as a % of the pot, with the written ceiling. Size up only through Ty's cap ladder (in the weekly review), never inside this review.
- **Worst case:** a bad day (all of the day's correlated bets lose, capped by the day stop) and a bad week (5 bad days, or the brake engaging). State both in dollars and as a % of the pot. Would Ty be OK losing that?
- **Kill switches:** confirm each one above exists in the code and is set in the live `.env`.

## 5. The gate to real money
- **Paper first:** a new strategy runs in the paper bot for a target written in advance (for example 20+ settled bets or 3 weeks), and paper results are compared with the backtest. Big gaps mean the backtest was wrong.
- **Then small:** real money starts at a fraction of planned size (its own per-series cap) and scales only after real results match paper.
- **Ty's yes:** paper to real and every size or limit increase needs Ty's explicit OK in the Director thread. List every strategy a changed limit feeds before asking (a limit raise once let an unproven football bet go live).

## 6. After a bad streak
- Is the streak inside what the backtest predicted (given the win rate, how often does a run this long happen)? If yes, keep following the rules and say so calmly. If no, pause that strategy to paper, rerun this review, and look for what changed in the market.
- Every loss that broke a rule becomes a dated rule plus a code check, so it can't happen twice.

## Output
For each section: what was checked, the evidence (numbers, file and line), and pass / concern / fail. Then:
- the verdict (PASS, PAPER ONLY or REJECT),
- the exact conditions to move up a level,
- the kill-switch numbers that will apply.

No trade, `.env` change, limit change or strategy switch happens because of this review alone. Ty decides; changes then go live through the normal path (Ty's OK, `.env` edit with a safe restart, code through the deploy skill).
