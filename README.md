# Best AI Shorts Formula — Lock Hook, Caption & Retention

[![make.fun · u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703](https://make.fun/badge/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703.svg)](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703)
[![rank](https://make.fun/badge/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703/hrtboxing1-gif/ai-shorts-formula-20261208/rank.svg)](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703)
[![reward](https://make.fun/badge/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703/hrtboxing1-gif/ai-shorts-formula-20261208/reward.svg)](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703)

An entry for the make.fun bounty "Best AI Shorts Formula — Lock Hook,
Caption & Retention" ($2, free entry). The brief: a compact, repeatable
formula for AI Shorts of 60 seconds or under — the hook template for the
first two seconds, the caption system, the retention beat map and the
tool chain — applied beat by beat to the example Short "I Let My AI Farm
a Testnet While I Slept". The sealed gate allows 1–280 characters.

## The formula

```
0-2s: 06:00 alarm close-up, VO 'My AI farmed overnight—then broke.' Loop: what broke? CAPS: word-by-word, Anton Bold, $ yellow, low. BEATS: 2-8 +$; 8-18 agent 02:00,03:30,05:00 1 line; 18-24 fail=re-hook; 24-30 now+'Tomorrow: fix?' TOOLS: Runway, 11Labs, CapCut, 1080x1920/30fps.
```

279 characters. Why this shape wins a Shorts editor's trust: the hook is
an exact copyable template (06:00 alarm close-up, the first spoken line,
the open loop "what broke?"); the caption rules leave nothing to guess
(word-by-word, Anton Bold, $ in yellow, low placement); the retention map
is second-by-second with a named re-hook at 18s and an ending that pays
off the loop and loops into tomorrow's question; and the tool chain names
the generator, the voice, the caption/cut tool and the exact output
format, so the same Short can be rerun tomorrow.

## Running it

```sh
python3 main.py
```

The script reads the formula from `entry.txt`, checks it first — 1–280
characters, not only white space, no leading or trailing blank space,
all four parts present (hook, captions, beats, tools) — then writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) and prints
it. After writing, it reads the file back to confirm the emitted text
matches the recorded formula exactly.

## Bounty

- Competition: https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703
- Prize: $2 across 3 places ($1 / $0.60 / $0.40)
- Entry: `entry.txt`
