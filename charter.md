# Operation charter

_Started 11 Oct 2026, two days before the team was split into named executives. Director: Claude. Owner (Ty): decides deposits, accounts, keys and permissions._

> Published copy: the money column, balances, dollar stops and Ty's personal goal are removed. Percentages and counts that define a rule are kept.

## The desks at the start

| Desk | What it does | Runs |
|---|---|---|
| **Memecoin Copy Desk** | Copies proven traders with risk rules: chase check, cold half-bets, bench rule, bad-day brake, dead-coin exit | Always on (the auto-trader) |
| **Talent Scout** | Finds and screens new traders daily: leaderboards, replay tests, front-run check | Daily, plus research agents |
| **Auto-tuner** | Promotes and benches traders and tunes filters from practice copies | Every 3 h |
| **Strategy Lab** | Paper-tests the bot's own strategies; passing ones graduate to small real trades | Always on |
| **Kalshi Markets Desk** | Crypto favorites, long-shot fade, weather | Always on, paper; live after approval |
| **Kalshi Sports Desk** | NFL: a sports-data win chance vs the Kalshi price | During games, paper until the backtest passes |
| **Research Desk** | One focused question at a time: new edges, post-mortems, playbook | Agents, on demand |
| **Risk Officer** | Limits, watchdog, daily loss stops, firm-wide drawdown | Watchdog every 15 min, plus the rules in code |
| **Reporter** | 8 AM report, ops journal, weekly report | Daily and weekly |
| **Director** | Morning, midday and evening reviews; weekly capital allocation; one lesson a day | Scheduled check-ins |

## Strategy lifecycle
**Idea → backtest → paper → small live → scale → watch for decay → retire.**
- No real money without a backtest or paper pass.
- Live results are judged against the paper ones. Real copies have run 5 to 20 points worse than practice copies.

## Standing rules
1. **Separate pots:** bot wallet, Kalshi and personal money. Results are tracked per pot; nothing moves between pots without Ty.
2. **Daily stops** on every desk that trades: the memecoin bot (a share of the start-of-day account), the Lab's own trades, and Kalshi live.
3. **Bad days shrink bets:**
   - the bad-day brake halves bets after a set loss in a day;
   - cold traders get half bets;
   - new traders are on probation.
4. **Never chase:**
   - skip entries more than 67% above the trader's price;
   - skip traders flipping in under 60 s;
   - skip coins pumped more than 60% in 30 s.
5. **Raising bet size needs Ty's OK.** The Director may cut risk at any time.
6. **Every change has evidence and a one-line note.** Every day ends with one lesson in the ops journal.
