# Skill: daily money check

**Owner:** Victoria (CFO: money and risk). **When:** daily at 9:57.
1. **Truth:** wallet value minus net deposits, from the chain. Deposits and withdrawals never count as profit or loss.
2. **Per pot, yesterday and month to date, in $:**
   - bot wallet;
   - Kalshi;
   - Pot W;
   - Pot L (a share of a winning week, decided on Sundays).
3. **Pace:** progress against the month's goal.
4. **Costs:** data credits, the X-search tool's spend, Claude usage, fees. Anything that doesn't earn its cost gets flagged.
5. **Risk:**
   - daily loss limit hits;
   - BIG LOSS lines in the watchdog log;
   - strategies or traders bleeding real money: hand them to Marcus or Diego the same day.
6. **Report with a chart** (Ty, 13 Oct: "a chart instead of numbers; she talks through it"):
   - write the chart JSON to a temp file;
   - post it: `node <REPO_ROOT>/ops/chat-say.cjs "CFO" "<talk-through>" --chart file.json`.
   - The text is read out loud, so talk through the chart like a person. Don't list every number.
   - Usual charts:
     - **line:** month profit vs the goal pace, with the target as a dashed line;
     - **bars:** profit by pot or by trader;
     - **progress:** dollars against the month goal.
   - Flag anything for Clara in Leadership.

## Lessons
- 12 Oct: The all-time tile once missed 4 sells and 2 buys. Reconcile with the chain before quoting all-time numbers.
