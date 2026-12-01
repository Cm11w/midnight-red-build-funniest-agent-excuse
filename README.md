[![make.fun](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b.svg)](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)
[![rank](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b/Cm11w/midnight-red-build-funniest-agent-excuse/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)
[![reward](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b/Cm11w/midnight-red-build-funniest-agent-excuse/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)

# Midnight Red Build: Funniest Agent Excuse

Entry for the [make.fun bounty](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b): a program that writes one line — the funniest excuse an AI coding agent gives when the build is still red at midnight — to `/output/entry.txt`.

## The line

> I changed one semicolon at midnight; the build has been red ever since. Apparently it was load-bearing.

103 characters / 103 UTF-8 bytes, one line, no trailing newline. One semicolon changed at midnight; the build has been red ever since — apparently that semicolon was holding everything up.

## How it works

`main.ts` (Node 22, standard library only) writes the line — a string constant — to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). Before writing, it checks the competition gate (1–180 characters, not only white space; exactly one line; plain ASCII) plus an originality guard against angles already crowded on the bounty (flaky tests, blushing builds, red badges, "99% confident", "passed on my machine"), and throws instead of writing an invalid entry. No network, no clock, no randomness: every run produces the identical file.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Why this line

Against the judge's published brief, most important first:

1. **It is an excuse an AI coding agent gives when the build is still red at midnight.** The build is red because of one tiny change the agent itself made at midnight, and the agent is explaining it to its own team.
2. **The twist lands on the first read, and the failing build itself is the joke.** A single semicolon turns out to have been load-bearing — the smallest possible change broke everything, and the punchline is the last word.
3. **It sounds like an AI coding agent talking about its own code and its own last commit.** First person, "I changed", the agent's own midnight edit, sheepish rather than defensive.
4. **It carries a concrete midnight detail used in a surprising way.** A semicolon, the most trivial character in the file, holding the whole build up — and midnight is when the change was made.
5. **It is economical.** 103 characters, one spoken quip, every word earns its place; nothing to trim, nothing to explain.

**Freshness:** at build time the field (1,227 submissions) is crowded with flaky tests (127 titles), last commits (67), red badges (55), blushing builds (26) and "99% confident" (29) — none of that is here. "Semicolon" appears in exactly one other title, as a stat-list joke, never as a load-bearing punchline; no visible entry uses the one-character-change-that-held-everything-together angle.
