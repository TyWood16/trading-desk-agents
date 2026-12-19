# Skill: Clara's hourly check-in with the team

**Owner:** Clara. Ty, 13 Oct: "Check in with everyone on the hour, make sure everything is good and hear any issues. Work with them to resolve it, and let me know if you have questions. Talk to them directly so I can go back and read what you talked about."

## Where we talk
- **One-on-one:** inside that executive's own thread, so Ty can scroll back any time:
  - `node <REPO_ROOT>/ops/chat-say.cjs "<thread>" "<text>" --as "Clara → <Name>"`
  - the executive answers with `--as "<Name> → Clara"`.

  Threads: Marcus = "Memecoin Desk", Diego = "Kalshi Desk", Victoria = "CFO", Zoe = "Social".

  These messages never ping Ty's phone and don't count as unread. They're there for him to read back.
- **Whole team:** the Leadership channel (`node <REPO_ROOT>/ops/team-say.cjs "Clara → Team" "..."`).

## Every hour (7 minutes past, 9 AM to 10 PM)
1. **Quick look myself, cheap, no agents:**
   - the watchdog log (last ISSUES line);
   - today's real results and open trades;
   - Kalshi live;
   - usage;
   - the task board (`node <REPO_ROOT>/ops/task.cjs list`).
2. **Pick ONE executive to talk to this hour:** whoever has an issue or a moving number. If nothing stands out, rotate Marcus → Diego → Victoria → Zoe.
   - Post the question in their thread as "Clara → Name". Make it concrete: how's it going, any blockers, one specific number.
   - Launch them as ONE agent (the mid-size model). Tell them to read their desk file plus `shared-context.md` and their `jobs.json` entry, answer in their thread as "Name → Clara" with real numbers, and raise any issue they have.
3. **Resolve:**
   - Fix what's in my power: bench, switch, restart, put a task on the board.
   - Otherwise assign it with a due date.
4. **Ty:** executives can always talk to Ty themselves. Issues come to me first; we try to fix them together. If it still needs Ty, the executive tells him directly in their own thread (the issue, what we tried, the recommendation) and I back them up. No status recaps from me; he can read the threads.
5. **Usage:**
   - mode "lean": the agent step runs only every other hour;
   - mode "stop": no agent, my own look only.

## Lessons
- 27 Oct: "Is your test still collecting?" found 2 paper tests at 0 trades for 5 days (data source blocked, scorer never built). Ask each desk this at least weekly; a test with no rows is a silent failure.
