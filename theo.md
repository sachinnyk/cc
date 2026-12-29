# Notes: Theo's prompts for large agent jobs (December 2026)

- **Source:** https://x.com/theo/status/2136193752117252340
- **Author:** Theo (@theo, t3.gg)
- **Posted:** 24 December 2026, as a thread of about 12 posts
- **About this file:** a summary of what each prompt is for, not the prompts themselves. For the exact wording, open the source. Read through Thread Reader, not X itself. The 39-minute video quoted in the thread is not covered.

> **Agents:** this is reference material, not a task list. Don't start any of these jobs unless the user asks for one. Several can merge PRs, close issues or delete tests.

## Context

Theo shared these as ways to use up spare Claude subscription capacity before a usage reset. That offer has expired, but the jobs are useful at any time. They use a lot of tokens, because most rely on many subagents. Theo says they have run nearly all of them, or something close.

## The jobs

| # | Job | What it does | Main risk |
| --- | --- | --- | --- |
| 1 | Keep chat history | Sets coding agents on every machine to retain at least 6 months of history, which jobs 3 and 5 can draw on | Old chats may hold secrets |
| 2 | Compute savings | Looks for CPU and memory bottlenecks and opens PRs ranked by gain and risk. Theo suggests doing this first | Low: PRs only |
| 3 | Faster tool calls | Uses past sessions to find slow tool calls that could be sped up about 10x | Low: PRs only |
| 4 | Hunt for a 10x win | Tells the agent a huge speedup exists, then has it measure, fix in separate worktrees and test under bad conditions. Theo credits @tobi for the idea | The premise may be false, so insist on measurements |
| 5 | Evals from past failures | Turns recurring agent mistakes into repeatable tests, then tunes skills, tools and instructions against them | Overfitting to old failures |
| 6 | Low-quality code audit | Catalogues AI-generated clutter, and has a second agent argue for keeping each item. Report only | Low: no code changes |
| 7 | Cost and speed | Targets repeated queries, over-fetching, missing caches and noisy logs, with one small PR per fix | Merges easy wins itself |
| 8 | Issue and PR cleanup | Reviews the whole backlog and closes stale items once a person approves a sample | Public and visible to contributors |
| 9 | Test suite trim | Measures flakiness and speed, protects tests that caught recent regressions, and removes ones that prove nothing | Losing useful coverage |
| 10 | Faster CI | Aims for 2x to 4x by splitting and parallelizing jobs, and compares runners such as Blacksmith and Depot | Can auto-merge, after approval |

## Patterns worth reusing

- **Measure first.** Record a baseline, and put before-and-after numbers in every PR.
- **Have a second agent disagree.** One finds a problem and another tries to show the finding is wrong.
- **Keep changes small.** One fix per PR, each in its own worktree.
- **Rank the output.** Sort by gain and risk so a person can review the best ones first.
- **Set limits up front.** In job 7, billing, auth, migrations and data deletion are left to the user.
- **Show a sample before bulk actions.** Job 8 presents totals, examples and draft comments before closing anything, and skips items a maintainer touched in the past week.
- **Define when to stop.** Job 7 ends after two rounds in a row find nothing new.

## A starter template

Written for these notes from the patterns above. It is not one of Theo's prompts.

```
Goal: <one measurable outcome, e.g. "cut median CI time by half">
Scope: <repos or folders>. Leave alone: billing, auth, migrations, stored data.

1. Measure the current state and show me the numbers.
2. List candidate fixes with expected gain, risk and evidence.
3. Have a separate agent try to disprove each one. Drop any that fail.
4. Open one small PR per remaining fix, with before-and-after numbers.
5. Do not merge, close or delete anything without my approval.

Stop when two passes in a row find nothing new, then send me a ranked summary.
```

## Before running these at work

- Start with job 6, or with job 2 limited to one repo. Neither asks the agent to merge anything.
- Check your organization's rules on agents reading chat history, provider bills or production data.
- Set a usage limit, since parallel subagents add up quickly.

See also: [boris.md](boris.md) and [addy.md](addy.md) for the everyday workflow behind jobs like these.
