# Trading Desk: a Claude Code agent team for risk-controlled market research

This repo shows how Ty ran a small market research and trading desk with a team of Claude Code agents in October 2026. A Chief of Staff agent, Clara, kept the schedule, launched the desk agents, checked in with them every hour and turned Ty's corrections into written rules. Five specialist desks each had their own lane: forex and futures, Kalshi prediction markets, memecoins, money and risk, and content. Ty owned the money and the keys. Nothing new touched real money without his OK.

It's a snapshot of the team as it ran: the agent briefs, the shared context every agent read first, the job descriptions, and the written process docs (skills) they worked to. There is no trading code here, and no keys, wallets, positions or results. See [What's not here, and why](#whats-not-here-and-why).

This is research tooling. Nothing here is financial advice, and nothing here claims a strategy makes money.

## Contents

- [How the work is split](#how-the-work-is-split)
- [The team](#the-team)
- [How work moves](#how-work-moves)
- [The daily schedule](#the-daily-schedule)
- [How a strategy earns real money](#how-a-strategy-earns-real-money)
- [Safety limits](#safety-limits)
- [What is automated and what Ty decides](#what-is-automated-and-what-ty-decides)
- [What we learned](#what-we-learned)
- [Where it ended up](#where-it-ended-up)
- [Repo map](#repo-map)
- [What's not here, and why](#whats-not-here-and-why)
- [License](#license)

## How the work is split

| Who | Does | Examples |
| --- | --- | --- |
| **Clara** (the main Claude Code session) | Runs the day, delegates, keeps the rules | standups, hourly check-ins, safe restarts, switching tested rules on, editing the shared memory |
| **Desk agents** (one background agent per session, launched by Clara) | Research and judgment in one lane | one money question per session, replay tests, proposals with evidence, the money check, post drafts |
| **Code** (the bots and the "code operators") | Anything mechanical or measurable | the copy bot and its exits, paper bots, the Kalshi live bot's guards, loss limits, the 15-minute watchdog, reports |
| **Ty** | Money, keys, limits and the public button | deposits, accounts, permissions, real money on anything new, higher limits, anything published |

Desks never change live code or place real orders themselves. They write a proposal for Clara with the exact config key and the evidence. Clara can switch on a rule that passed the tests. Anything that adds real money or raises a limit goes to Ty.

## The team

Each executive has a brief in `desks/` (identity, lane, routine, rules, lessons) and an entry in `jobs.json` (what they own, do every day, can decide, must ask Ty first, and never do). Every agent reads `shared-context.md` first.

| Executive | Title | Lane | Operators | Desk session |
| --- | --- | --- | --- | --- |
| [Clara](desks/clara.md) | Chief of Staff (Director) | the whole team | Maya (research), Leo (UX), Ava (UI), Penny (usage, code) | always on |
| [Andre](desks/andre.md) | Head of Forex & Futures | currency pairs, gold, index futures | Maya (backtests, shared) | 7:47 and 8:47 weekdays (retired 27 Oct) |
| [Diego](desks/diego.md) | Head of Prediction Markets | Kalshi only | Jordan (sports), Kai (rewards tests) | 9:37 |
| [Marcus](desks/marcus.md) | Head of Memecoins | Solana memecoins only | Sarah (talent scout), Theo (auto-tuner, code), Priya (strategy lab), Ivan (quant) | 9:07 |
| [Victoria](desks/victoria.md) | CFO: money and risk | money, costs and risk across every pot | Elena (risk, code), Rex (watchdog, code), Sam (reporter, code) | 9:57 |
| [Zoe](desks/zoe.md) | Chief Content Officer | content and audience growth | Nina (growth) | 9:17 PM |

Lanes are strict. Marcus never mentions Kalshi, Diego never mentions memecoins, and Andre sticks to forex, gold and futures. In a desk's thread only that desk's executive answers Ty. Nobody writes as another person on the team, Clara included.

## How work moves

```mermaid
flowchart TD
    Ty{{Ty: money, keys, limits, publishing}}
    Clara[Clara: Chief of Staff]
    Shared[(shared-context.md, jobs.json, skills/)]
    Ty <-->|Director thread| Clara
    Clara -->|scheduled session, standup notes, hourly question| Desks
    subgraph Desks[Desk agents]
        Andre[Andre: forex and futures]
        Diego[Diego: Kalshi]
        Marcus[Marcus: memecoins]
        Victoria[Victoria: CFO]
        Zoe[Zoe: content]
    end
    Shared -.->|read first, every session| Desks
    Desks -->|proposal: config key plus replay-test evidence| Clara
    Victoria -->|bleeding strategy, same day| Diego
    Victoria -->|bleeding strategy, same day| Marcus
    Clara -->|tested rule behind a config key, safe restart| Code[Bots and paper bots]
    Clara -->|real money on anything new, higher limits| Ty
    Zoe -->|draft for approval| Ty
    Code -->|trade log, paper results, watch log| Desks
```

Hand-offs are written down, not remembered:

- **Desk files.** Each brief has a "Notes from the Director" section Clara writes at standup (praise, one question, today's priority) and a "My replies" section the desk answers first thing.
- **Threads.** Each executive has a chat thread with Ty. Clara's one-on-one questions go into that thread as "Clara → Name" so Ty can read back without being pinged. The Team Room is where executives talk to each other.
- **Issues.** A desk takes a problem to Clara first. If it still needs Ty, the desk tells him in its own thread: the issue, what they tried, and the recommendation.
- **Task board.** Delegated work gets an owner and a due date.
- **Research notes.** Every study writes `research/<topic>.md` with the verdict first, failed ideas included, so nobody redoes them.
- **Lessons.** When Ty or Clara corrects a job, the person who did it adds a dated line to that skill's Lessons. Clara moves lessons that apply to everyone into the shared context.

## The daily schedule

Clara's scheduled tasks, US Eastern time. Each desk session is one agent that reads its desk file and follows it. The full table is in [desks/clara.md](desks/clara.md#the-schedule-she-keeps-us-eastern).

| Time | Job |
| --- | --- |
| 8:17 | Morning review: overnight results, open positions, risk |
| 8:31 | Standup: each desk's yesterday against expectation, the biggest profit left on the table and who owns it |
| 9:07 / 9:37 / 9:57 | Marcus, Diego and Victoria sessions |
| 7 past each hour, 9 AM to 10 PM | Clara's check-in with one executive ([skill](skills/ask-an-executive.md)) |
| 13:13 | Research slot: the top item on the backlog |
| 21:07 | Evening review |
| 21:17 | Zoe's session |
| every 15 min | Watch tick: is the watchdog log fresh, any BIG LOSS line to act on |
| Sunday | Weekly review with the CFO: scorecard, bench, costs |

Claude usage has its own limits. Penny, a usage script, sets a mode (normal, lean, stop). In lean mode the hourly agent step runs every other hour, and in stop mode Clara only looks at the logs herself. Hourly check-ins launch the executive on Sonnet; the morning clock-ins use Haiku.

## How a strategy earns real money

The lifecycle from the [charter](charter.md): **idea → backtest → paper → small live → scale → watch for decay → retire.** No real money without a backtest or paper pass, and live results are judged against paper.

1. **Write the rule as the bot would run it.** Exact trigger, size, and when it's checked.
2. **Replay test** ([skill](skills/replay-test.md)). Run it on real trades and cached price paths with realistic fills and fees. The bar has three parts, and all must hold: more dollars in both halves of the data (split by time), still better with the single best trade removed, and not dependent on one coin.
3. **Write the bar before the numbers.** Marcus's desk froze a 6-line pass bar before any results came in, including a random-entry control. Forward tests were frozen the same way: rule, filters, exits, costs, date window and judge, all written down before the data existed. Miss any line and the idea is dead, with no re-cutting.
4. **Paper.** The idea runs in a paper bot against live markets for a target written in advance, and paper is compared with the backtest.
5. **Strategy review** ([skill](.claude/skills/strategy-review/SKILL.md)). Before anything on the Kalshi desk touches real money, a skeptical review checks: is the edge real, is the backtest honest (look-ahead, maker fills, fees), can it be traded at our size, how much can it lose. Verdict: PASS, PAPER ONLY or REJECT. The review only advises.
6. **Small live, behind a config key.** A winner ships behind a key that defaults to today's behavior. Clara switches it on and restarts safely. Real money on anything new needs Ty's yes, and new series start at their own small cap.
7. **Watch for decay.** Victoria's daily money check hands any bleeding strategy back to its desk the same day.

Some of the backtests behind this (the files aren't included):

- **Kalshi:** 16 versions of four ideas tested on 25,725 settled markets with hourly prices, January 2025 to October 2026, after fees. A patient (maker) order only counted as filled if a later trade printed below its price.
- **Bitcoin, Ether and Solana chart setups:** 24 setups with 0.3% round-trip costs. A pass meant making money in the recent period, in most years, and beating random entries with the same stop and target 9 times out of 10. None of the 24 passed.
- **Copy trading:** each candidate wallet's round trips were rebuilt and replayed with a 2-second delay, using the coin's real prices and fees.
- **Forex:** setups that passed on 2 years of data were re-run on 2010 to 2024 with the same settings. All five failed, and that result went into the replay-test skill as a lesson.

## Safety limits

**Memecoin auto-trader**
- It runs from a separate burner wallet, funded only with money Ty is willing to lose. The private key sits in a local `.env` and is never printed or shared.
- Auto-trading starts OFF every time a key is added. Turning it on is a button press on the page, with each copied trader ticked one by one.
- Alerts-only mode never touches a wallet or keys. Ty's own wallet is shown read-only, from its public address.
- Size and safety settings: `BUY_USD`, `STOP_LOSS_PCT`, `MAX_HOLD_MIN`, `MAX_OPEN_POSITIONS`, `DAILY_LOSS_LIMIT_SOL`. It sells when the copied trader starts selling, or on the stop-loss or max hold time.
- Never-chase filters skip entries more than 67% above the trader's price, traders flipping in under 60 seconds, and coins up more than 60% in 30 seconds.
- A bad-day brake halves bets after a set daily loss. Cold traders get half bets, new traders start on probation at half size, and the bench rule takes a trader off real money after 10+ net-negative closed copies.

**Kalshi live bot**
- It only mirrors a paper order with real money when the strategy is on the live list (`KALSHI_LIVE_STRATEGIES`), the series is allowed, the price is inside the tested band, and the order is post-only maker.
- Kill switches are checked before each order: a daily stop, an open-exposure cap and a daily spend cap.
- Win-rate brake: if fewer than 75% of the last 20 settled live bets won, bet size drops and Ty is told.
- Losing-streak stop: 2 losses in a row shrinks bets until a win, and 3 in a row pauses live betting until Ty OKs it.
- The desk never moves money in or out of Kalshi. Each bet moves only its own cost to the market's shard.

**Forex demo tool** (before the desk was shut)
- Practice account only. It refuses a trade without a stop and a target, with reward under 1.5× risk, with risk over 5%, a 3rd open trade, a 4th trade of the day, or after a −10% day or −20% week.
- A live pot would have had its own kill switch. US-legal brokers only.

**Firm-wide rules** ([shared context](shared-context.md), [charter](charter.md))
- Money pots are separate, and nothing moves between them without Ty.
- Raising bet size needs Ty's OK. Clara may cut risk at any time, and the risk code can only lower bets.
- Never print keys, kill processes, use proxies or work around a permission denial.
- Restart only with zero open positions ([skill](skills/safe-restart.md)).

## What is automated and what Ty decides

Automated by code, with no agent involved:

- The copy bot's entries and exits inside its settings, and the paper bots.
- The Kalshi live bot's orders inside its guards.
- Loss limits, the bad-day brake and the losing-streak stop.
- Health checks every 15 minutes, the morning report and the weekly summary.
- Promoting and benching practice traders inside the agreed bars.
- The usage mode.

Done by agents, with written rules and a reviewer after them:

- Research questions, replay tests and proposals (desks).
- The daily money check and cost review (Victoria).
- Post drafts (Zoe).
- Standups, check-ins, task assignment, switching tested rules on and off, benching losing traders, safe restarts, and the shared memory (Clara).

Decided by Ty:

- Deposits, accounts, keys and permissions.
- Real money on any new strategy, any higher limit or bet size, and resuming after a 3-loss pause.
- Turning auto-trading on.
- Moving money between pots.
- Paid tools and data.
- Anything public. Zoe drafts; Ty posts.

## What we learned

From the Lessons sections in the skills and desk files.

1. **Count the versions you tried.** Testing 26 versions on 2 years and keeping the best is a trap. Every "promising" result now gets checked on 10+ years with the same parameters before Ty hears about it.
2. **Practice numbers flatter you.** Real copies ran 5 to 20 points worse than practice copies, mostly in exits and fill speed. Practice scores now carry a realistic sell-impact haircut, and on honest scores the whole bench came out negative, so nobody was promoted.
3. **Remove the best trade first.** One period's profit turned out to be two outliers. Results are now reported without the best trade before anything else.
4. **Write the bar before the numbers.** A pre-set bar makes a fail clean and stops anyone re-cutting the data until it passes.
5. **A finding that isn't coded isn't a guard.** A "don't bet above X" result sat in a note for two days and cost money. Every "don't do X" result now becomes a config or code rule the same day, or a dated task.
6. **A test with no rows is a silent failure.** Two paper tests sat at zero trades for five days because their data source was blocked. Clara now asks each desk weekly whether its tests are still collecting.
7. **Never estimate a number for Ty.** Clara put estimated values on a chart and had to correct it, and once quoted a price from memory that was off by more than half. Every number now comes from the results file or a live lookup, with its source.
8. **A backtest that takes every strike is not the bot.** Compare bet by bet against what the live bot actually did before blaming fills.
9. **Small agents need exact paths.** Haiku agents wrote memory to the wrong files twice. Prompts now name the exact file, and the result gets checked.

## Where it ended up

Ty shut the forex desk down on 27 October 2026 and Andre was retired. By 31 October the Kalshi desk was the only one placing real orders, and Clara moved from Ty's PC to an always-on server.

## Repo map

```
README.md
shared-context.md        what every agent reads first: who Ty is, the org chart, how issues reach him, the standing rules
jobs.json                every agent's job: owns, daily, decides, asks Ty first, never
charter.md               the first operating charter (11 Oct): desks, strategy lifecycle, standing rules
desks/
  clara.md               Chief of Staff: session start, the schedule she keeps, what she decides
  andre.md               Forex & Futures (retired 27 Oct)
  diego.md               Kalshi prediction markets, and the live bot's guards
  marcus.md              Memecoins, and the pre-set pass bar
  victoria.md            CFO: money, costs and risk
  zoe.md                 Content
skills/                  recipes for recurring jobs, each with dated Lessons
  replay-test.md         the evidence bar for any rule change
  ask-an-executive.md    Clara's hourly check-in
  daily-standup.md       Clara's standup
  desk-update.md         how to message Ty
  bench-or-promote.md    promotion and bench bars for copied traders
  talent-hunt.md         daily screen for new traders (practice only)
  kalshi-bet-review.md   Diego's daily review
  money-check.md         Victoria's daily money check
  social-post.md         Zoe's daily draft
  page-edit.md           editing the desk's local site
  safe-restart.md        restarting the bot without breaking an open trade
.claude/skills/strategy-review/
  SKILL.md               skeptical review before any Kalshi strategy touches real money
  references/kalshi-live-lessons.md   lessons from other live Kalshi bots (adapted, MIT sources credited)
```

## What's not here, and why

- **No trading code.** The bots, paper bots, the Kalshi live bot, the watchdog, the chat and task tools and the local site are private. Commands in the docs (`ops/chat-say.cjs`, `ops/task.cjs` and others) refer to that code and won't run from this repo.
- **No keys, wallets or accounts.** No API keys, private keys, wallet addresses, account IDs or server names. The real system reads keys from a local `.env` that was never committed.
- **No positions, trades or results.** Trade logs, balances, deposits, P&L, bet sizes and dollar limits are removed from every file. Where a limit matters, it's named by its config key.
- **No traders or channels.** Names and nicknames of the traders the bot watched, the coins it traded, and the public channels it read are removed.
- **No research data or study write-ups.** The backtests listed above are described from their write-ups, which aren't included.
- **Ty's personal notes and goals.** The mission statement, the owner's personal details and the dated standup notes are private. The briefs keep the rules that came out of them.
- **Paths are placeholders.** `<REPO_ROOT>` stands for the private project folder.
- **Dates are as they were.** Rules carry the date they were added ("Ty, 13 Oct") because the team kept a dated history of why each rule exists.

## License

All files are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE). The Kalshi lessons reference adapts two MIT-licensed projects, credited in the file.

This is research tooling built for one person's own account. It is not financial advice, an offer to manage money, or a recommendation to trade anything.
