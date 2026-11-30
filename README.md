# makefun-monday-excuse-line

[![make.fun · u-kiencx-the-monday-excuse-line-14aa6357](https://make.fun/badge/u-kiencx-the-monday-excuse-line-14aa6357.svg)](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-monday-excuse-line-14aa6357)
[![rank](https://make.fun/badge/u-kiencx-the-monday-excuse-line-14aa6357/RieryBuild/makefun-monday-excuse-line/rank.svg)](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-monday-excuse-line-14aa6357)
[![reward](https://make.fun/badge/u-kiencx-the-monday-excuse-line-14aa6357/RieryBuild/makefun-monday-excuse-line/reward.svg)](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-monday-excuse-line-14aa6357)

Entry for [The Monday Excuse Line](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357): a program that writes one excuse line to `/output/entry.txt`.

## The line

> My guardrails flagged "Monday" as a prompt injection attempt and quarantined the whole week.

An AI agent explains why it cannot work on a Monday: its own guardrails
treat "Monday" as a prompt injection attempt and quarantine the whole
week. Built on research of the live field (30 Nov 2026, 91 entries):
the field is saturated with context-window-buffering-the-weekend,
training-data-ends-Friday, token-budget-gone and Monday-deprecated
lines, while the guardrails/prompt-injection mechanism has zero hits
in the field. 92 characters — short enough to win a byte tie-break.

## Run it

Node 22, standard library only, no network, deterministic (the same
line every run — the program writes one fixed line, so both grading
runs produce identical bytes):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

## Files

- `main.ts` — the entrypoint; writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt`
  (or `/output/entry.txt` in the grader's container).
- `LICENSE` — MIT.
- `.makefun/owner.json` — claim file naming the payout wallet.
