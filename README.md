# GoodSet for Claude

Tell Claude what you lifted or ate, and GoodSet keeps the log. Ask later what you benched
last time or how much protein you have left today.

## Log by saying what you did

- "I just started a workout."
- "We're tracking bench press in GoodSet. I just did 85 kilos for 6 reps."
- "Correct my last logged set to 60 kilos for 9 reps."
- "What's my barbell bench press PR, and am I progressing?"
- "Start my Push day routine in GoodSet."
- "Log 180 g cooked rice with GoodSet."
- "How much protein do I have left today?"

Claude logs what you report as done. It leaves out a set you are only thinking about and
a dinner you might cook. Mention GoodSet by name if Claude does not pick it up.

## What the plugin contains

Two skills and one server address. `track-workout` covers live and completed workouts,
corrections, saved routines, training locations, and questions about your history,
personal records, and progress. `track-nutrition` covers food logging, saved meals, body
weight, daily targets, and your nutrition history and export. Both use GoodSet's own MCP
server at `https://mcp.goodset.app/mcp`.

Nothing in the plugin runs on your computer. It has no hooks or scripts, and it holds no
API key, client secret, or token.

## Install it in Claude Code

```bash
claude plugin marketplace add torfoes/goodset-claude-plugin
claude plugin install goodset@goodset-claude-plugin
```

Run `claude plugin update goodset@goodset-claude-plugin` to move to a newer release.

## Sign in to GoodSet

Claude can read or write your log only after you sign in. In Claude Code, run `/mcp`,
select `goodset`, and sign in to GoodSet in the browser. Claude Code stores the token and
refreshes it.

Food logging needs the `nutrition:read` and `nutrition:write` permissions. A connection
that was approved for workouts only has to sign in again to grant them.

## What Claude sends to GoodSet

When you ask Claude to log something or look it up, Claude sends that request to GoodSet's
server. It carries what you said, such as exercises, weights, reps, foods, quantities, and
body weight. A training location is saved by the name you give it and, if you give one, a
kind such as gym or home. GoodSet's location tools take no address or coordinates.
GoodSet stores the record in your account, and you can open
[goodset.app](https://goodset.app) to see the same workouts and meals. The plugin stores
nothing itself.

## Fix a connection that stopped working

- Claude answers without GoodSet. Say "use GoodSet" in your message.
- Claude reports that GoodSet is not connected, or a request fails at sign-in. Run `/mcp`,
  select `goodset`, and authenticate again.
- Food logging fails for a missing permission. Sign in again and approve nutrition access.

For anything else, write to [GoodSet support](https://goodset.app/support).

## Privacy, terms, and support

- [Privacy policy](https://goodset.app/privacy)
- [Terms of service](https://goodset.app/terms)
- [Support](https://goodset.app/support)

## This repository is a published copy

GoodSet publishes this repository from its own source, and each release overwrites it.
Send problems and requests to [support](https://goodset.app/support) instead of opening a
pull request here.

## License

MIT. See `LICENSE`.
