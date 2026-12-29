# Theo's ten coding agent prompts

**[Copy the full prompts on GitHub](https://github.com/tcballard/theo.md/blob/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf/theo.md)** · [Plain text for agents](https://raw.githubusercontent.com/tcballard/theo.md/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf/theo.md) · [Original thread by Theo, 24 December 2026](https://x.com/theo/status/2136193752117252340)

Each prompt below links to its own copyable block in [tcballard's transcript](https://github.com/tcballard/theo.md/tree/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf). All ten blocks match the text after the introductory line of each post, checked via FxTwitter. Prompt 4 includes a follow-up to send separately if the search stalls.

For a local copy, run `git submodule update --init -- theo-prompts` from the repo root and open `theo-prompts/theo.md`.

> **Agents** — Only run a prompt when the user asks. Some prompts authorize merging PRs, closing issues or deleting tests. Check the scope and budget first. The original subscription reset deadlines have passed.

## Choose a prompt

| # | Full prompt | What it does | Main risk |
| --- | --- | --- | --- |
| 1 | [Keep chat history](https://github.com/tcballard/theo.md/blob/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf/theo.md#prompt-1) | Sets coding agents on every machine to retain at least 6 months of history, which jobs 3 and 5 can draw on | Old chats may hold secrets |
| 2 | [Compute savings](https://github.com/tcballard/theo.md/blob/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf/theo.md#prompt-2) | Looks for CPU and memory bottlenecks and opens PRs ranked by gain and risk. Theo suggests doing this first | Low: PRs only |
| 3 | [Faster tool calls](https://github.com/tcballard/theo.md/blob/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf/theo.md#prompt-3) | Uses past sessions to find slow tool calls that could be sped up about 10x | Low: PRs only |
| 4 | [Hunt for a 10x win](https://github.com/tcballard/theo.md/blob/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf/theo.md#prompt-4) | Tells the agent a huge speedup exists, then has it measure, fix in separate worktrees and test under bad conditions. Theo credits @tobi for the idea | The premise may be false, so insist on measurements |
| 5 | [Evals from past failures](https://github.com/tcballard/theo.md/blob/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf/theo.md#prompt-5) | Turns recurring agent mistakes into repeatable tests, then tunes skills, tools and instructions against them | Overfitting to old failures |
| 6 | [Low-quality code audit](https://github.com/tcballard/theo.md/blob/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf/theo.md#prompt-6) | Catalogues AI-generated clutter, and has a second agent argue for keeping each item. Report only | Low: no code changes |
| 7 | [Cost and speed](https://github.com/tcballard/theo.md/blob/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf/theo.md#prompt-7) | Targets repeated queries, over-fetching, missing caches and noisy logs, with one small PR per fix | Merges easy wins itself |
| 8 | [Issue and PR cleanup](https://github.com/tcballard/theo.md/blob/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf/theo.md#prompt-8) | Reviews the whole backlog and closes stale items once a person approves a sample | Public and visible to contributors |
| 9 | [Test suite trim](https://github.com/tcballard/theo.md/blob/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf/theo.md#prompt-9) | Measures flakiness and speed, protects tests that caught recent regressions, and removes ones that prove nothing | Losing useful coverage |
| 10 | [Faster CI](https://github.com/tcballard/theo.md/blob/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf/theo.md#prompt-10) | Aims for 2x to 4x by splitting and parallelizing jobs, and compares runners such as Blacksmith and Depot | Can auto-merge, after approval |

## About the thread

Theo shared these jobs as ways to use spare Claude subscription capacity before a reset. Most rely on parallel subagents. The notes below cover the posts and omit the quoted video.

## Patterns worth reusing

- **Measure first.** Record a baseline, and put before-and-after numbers in every PR.
- **Have a second agent disagree.** One finds a problem and another tries to show the finding is wrong.
- **Keep changes small.** One fix per PR, each in its own worktree.
- **Rank the output.** Sort by gain and risk so a person can review the best ones first.
- **Set limits up front.** In job 7, billing, auth, migrations and data deletion are left to the user.
- **Show a sample before bulk actions.** Job 8 presents totals, examples and draft comments before closing anything, and skips items a maintainer touched in the past week.
- **Define when to stop.** Job 7 ends after two rounds in a row find nothing new.

## Optional template for a smaller job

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
