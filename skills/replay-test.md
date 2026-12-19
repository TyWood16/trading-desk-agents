# Skill: replay test (the evidence bar)

**Use when:** proposing any change to buying, selling, sizing or a trader, or any Kalshi rule.

## Steps
1. Write down the rule as the bot would run it: exact trigger, size and when it is checked.
2. Data: real trades from the bot's trade log (truth) and practice copies from the practice log. Use cached price paths and the existing replay scripts before you spend data credits (each session has a fixed budget).
3. **Realistic fills:**
   - sells right after the trader sells fill about **7.6%** below the price before their sell, and **13.6%** when we're up 2x+;
   - sells triggered by our own price rules fill within about **1%**;
   - add fees, plus a 5 s lag check.
4. Compare against today's rules, in dollars.
5. **Pass bar (all three):** more dollars in BOTH halves (split by time), AND still better with the single best trade removed, AND it doesn't depend on one coin.
6. Write `research/<topic>.md` with the verdict line first and one table. Put failed ideas in it too, so nobody redoes them.
7. A winner goes in behind a config key that defaults to today's behavior (`node --check`). Then hand it to Clara, who switches it on and restarts.

## Lessons
- 13 Oct: Tight trailing stops (40 to 45% from the peak) cut the biggest runners short. Test every exit idea against the biggest runners.
- 13 Oct: Any tripwire tighter than the normal post-sell dip (8 to 14%) fires on noise. One coin was sold 5 s after the trader and then ran to 22x.
- 12 Oct: Real copies run about 10 points below practice copies, and the gap is in exits. Don't trust practice-only wins on exits.
- 13 Oct: Testing 26 versions on 2 years and keeping the best ones is a trap. A gold setup "passed" at 66% wins and profit factor 1.62, then lost in 16 of 17 earlier years (profit factor about 0.3). Before calling anything promising to Ty: test it on long history (10+ years) with the SAME parameters, and count how many versions were tried.
- 16 Oct (Andre): a limit order that fills INSIDE a bar may not use that bar's other extreme (its low or high may have come first), and a "flipped" limit trade must enter as a stop order at the fill price, never at that bar's open. Getting this wrong turned profit factor 1.0 into a fake 1.3 on 8 markets.
