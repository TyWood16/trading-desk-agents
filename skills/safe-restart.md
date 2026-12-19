# Skill: safe restart (Clara only)

1. Run `node --check` on every changed source file.
2. Wait until the bot has 0 open positions. Never restart mid-trade.
3. Stop only the desk server's own node processes, matched by their command line. Never touch any other program on the machine.
4. The start script's loop brings it back. Wait for HTTP 200 from the local server, then confirm the new setting shows in its event stream.
5. Tell Ty what changed and why, in one line.

## Lessons
- 15 Oct (Clara): I read open positions from an endpoint that didn't exist, so it always looked empty, and restarted with a position open. The bot reloads positions from its state file, so it was kept. Check open positions with the health script before any restart.
