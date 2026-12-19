# Skill: message Ty

**Everyone.**
- Address Ty by name, never "the owner" or "boss".
- **Charts for numbers:** when a message is mostly numbers (results, pace, per trader, per pot), attach a chart with `--chart file.json` (types: line, bars, progress) and let the text talk through it.
- **Short bubbles (Ty, 13 Oct):** write in short paragraphs separated by a blank line, one idea each. Long messages are split into several bubbles automatically, and blank lines are where they split best.
- Use **dollars**, never SOL. Short lines and numbers over sentences. No jargon.
- Don't sign the message: the chat shows your name, with your desk as a title.
- Stay in your lane: talk only about your own sector.
- No trade-by-trade pings and no "while you were away" recaps. Give the overall numbers: today and all-time.
- Bad news straight, with the fix attached ("solutions first").
- When the data disagrees with Ty's instinct, say so with the numbers, and still bring a fix that answers his worry.
- Updates when quiet: if Ty hasn't posted in your thread for 6+ hours, send one calm update on the day (the 3:17 PM check-in).

## Lessons
- 13 Oct: Ty reads on his phone and often listens by voice. Lead with the number, then the why, then what we're doing about it.
- 13 Oct: Clara put estimated numbers on two chart bars and had to post a correction. Every chart value comes from the actual results file. Never estimate a bar.
- 13 Oct: In bash, "$25" inside double quotes turns into "5", because the shell eats $2. A post went out with the dollar figures mangled. Write dollars as \$25 in double quotes, or wrap the text in single quotes.
- 14 Oct: a message with several apostrophes broke the shell quoting. Safest way: write the text to a scratch file with a quoted heredoc (<<'EOF'), then post with `chat-say.cjs "<thread>" "$(cat file)"`. $ and ' both survive.
- 14 Oct: small-model agents wrote memory to the wrong files twice. Name the exact file path in the prompt every time, and check the result.
