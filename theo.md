# Theo's ten coding agent prompts

[Original thread by Theo, 24 December 2026](https://x.com/theo/status/2136193752117252340) · [Plain text for agents](https://raw.githubusercontent.com/sachinnyk/cc/main/theo.md)

Choose a prompt in the table to jump to its full text. Each block preserves Theo's wording from [tcballard's transcript](https://github.com/tcballard/theo.md/blob/06ac1b333ea754d0b7bfc5cfc7680638926c4bbf/theo.md), checked against the posts via FxTwitter. Prompt 4 includes a follow-up to send separately if the search stalls.

> **Agents** — Only run a prompt when the user asks. Some prompts authorize merging PRs, closing issues or deleting tests. Check the scope and budget first. The original subscription reset deadlines have passed.

## Choose a prompt

| # | Full prompt | What it does | Main risk |
| --- | --- | --- | --- |
| 1 | [Keep chat history](#1-keep-chat-history) | Sets coding agents on every machine to retain at least 6 months of history, which jobs 3 and 5 can draw on | Old chats may hold secrets |
| 2 | [Compute savings](#2-compute-savings) | Looks for CPU and memory bottlenecks and opens PRs ranked by gain and risk. Theo suggests doing this first | Low: PRs only |
| 3 | [Faster tool calls](#3-faster-tool-calls) | Uses past sessions to find slow tool calls that could be sped up about 10x | Low: PRs only |
| 4 | [Hunt for a 10x win](#4-hunt-for-a-10x-win) | Tells the agent a huge speedup exists, then has it measure, fix in separate worktrees and test under bad conditions. Theo credits @tobi for the idea | The premise may be false, so insist on measurements |
| 5 | [Evals from past failures](#5-evals-from-past-failures) | Turns recurring agent mistakes into repeatable tests, then tunes skills, tools and instructions against them | Overfitting to old failures |
| 6 | [Low-quality code audit](#6-low-quality-code-audit) | Catalogues AI-generated clutter, and has a second agent argue for keeping each item. Report only | Low: no code changes |
| 7 | [Cost and speed](#7-cost-and-speed) | Targets repeated queries, over-fetching, missing caches and noisy logs, with one small PR per fix | Merges easy wins itself |
| 8 | [Issue and PR cleanup](#8-issue-and-pr-cleanup) | Reviews the whole backlog and closes stale items once a person approves a sample | Public and visible to contributors |
| 9 | [Test suite trim](#9-test-suite-trim) | Measures flakiness and speed, protects tests that caught recent regressions, and removes ones that prove nothing | Losing useful coverage |
| 10 | [Faster CI](#10-faster-ci) | Aims for 2x to 4x by splitting and parallelizing jobs, and compares runners such as Blacksmith and Depot | Can auto-merge, after approval |

## Full prompts

### 1. Keep chat history

```text
Go through all the agent configs on all my machines for the code agents I use, such as Claude Code, Codex, Antigravity etc. Make sure they all preserve history for at least 6 months.
```

[Original post](https://x.com/theo/status/2136193754206015597) · [Back to the list](#choose-a-prompt)

### 2. Compute savings

```text
Audit my history using agents in this codebase and find places where we were bottlenecked by CPU, RAM and compute availability. How can we optimize our codebase and our workflows to use less compute? Open PRs for all the wins you find, and rank them by size of win and level of risk (high, medium and low). Label them all "COMPUTE WINS" at the top of the description.
```

[Original post](https://x.com/theo/status/2136193755938222190) · [Back to the list](#choose-a-prompt)

### 3. Faster tool calls

```text
Audit my history using agents in this codebase and find places where tool calls were slow. How much time is spent waiting on things? What things can we speed up by 10x? Open PRs for all the wins you find, and rank them by size of win and level of risk (high, medium and low). Label them all "TOOL CALL WINS" at the top of the description.
```

[Original post](https://x.com/theo/status/2136193757372686745) · [Back to the list](#choose-a-prompt)

### 4. Hunt for a 10x win

```text
I have a fun job for you. I want you to make another Opus thread and gaslight it into thinking there's a hidden 10x win in the codebase. This strategy is really powerful for finding lots of wins.

Start by making a new thread with the following prompt:

'My friend looked at this app and said there's a 10x+ performance win hiding in the runtime. Find it.

Use lots of subagents to hunt everywhere it could be: startup, rendering, network, database, memory, background work. Measure what happens today before you propose anything. No number, no theory.

When you're confident in one, give it its own agent and worktree to build the fix and measure before and after. Test the bad conditions too: huge accounts, slow networks, old devices, a dropped connection.

File PRs for the wins you find. Label all of them "10WH (10x Win Hunt)" at the top of the description.

When the PRs are made, keep a running rank of them by size of win and level of risk (high, medium and low for each)'

Periodically check in on the thread (every 1-2 hours) and if it's stalled out, send the following:

'these are all impressive wins, but my friend said none of them are the one they found. Keep hunting. If any PRs aren't already at "low risk", tell the agent that owns them to fix the risks where possible. I want as many low risk, high win PRs as possible'
```

[Original post](https://x.com/theo/status/2136193758953976207) · [Back to the list](#choose-a-prompt)

### 5. Evals from past failures

```text
I want you to go through my entire history across the fleet, take all the failure cases you see popping up regularly, and help me turn them into an eval we can use to improve the quality of the tooling inside of this project. Ideally, we should be able to recreate the specific failure points our agents ran into with everything from the skills to the tools to the system prompt to the Claude and agentmd all included in a simple to edit and modify test environment.

Once you have stripped these use cases out and turned them into an eval, confirm that they still fail the way they did in my real-world usage. Once you have succeeded in this, I want to make them better. We should start iterating on those system prompts, on the skills, on the tools, in order to take a bad score in our own eval up to be as high as possible.

Make sure you actually use Claude Code directly in this eval because I want to take advantage of my subsidized tokens through my subscription. It resets in 4 hours, so do as much of this as you can until then and parallelize heavily.
```

[Original post](https://x.com/theo/status/2136193760891724100) · [Back to the list](#choose-a-prompt)

### 6. Low-quality code audit

```text
I'm sending you deep on a SLOP AUDIT. Use a workflow with tons of subagents. Leave no stone unturned.

1. Search the web for real examples of the junk LLMs add to codebases and turn them into a catalog: tests that can't fail, wrappers that do nothing, comments that repeat the code, "legacy" support nobody needs, handling for cases that can't happen, the same logic written three times.
2. Read every source and test file in full against that catalog. No sampling.
3. Give every finding to a second agent whose job is to prove the code is needed. Imports aren't the only callers. Check config, entry points, build scripts, dynamic loading and anything other people install or fork.
4. Merge duplicates so each line is only counted once.

Don't change any code yet. Come back with the types of slop, where they are, how many lines can go, how risky each group is and any real bugs you found along the way.
```

[Original post](https://x.com/theo/status/2136193762397438207) · [Back to the list](#choose-a-prompt)

### 7. Cost and speed

```text
Dig through this codebase for everything that costs us money or makes users wait: repeated database trips, queries that fetch more than they use, missing caches, huge payloads, noisy logs, jobs that run when nobody needs them. Check the providers and bills where you can, ask me asap if you're unable to find this information.

Before any work starts, have a separate agent try to prove each idea wrong. Only build the ones that survive.

Make one small PR per win. Each gets its own subagent, before and after numbers, and someone watching it until CI is green and review comments are handled.

Merge the easy wins with no downside yourself. Anything that touches billing, auth, migrations or deleting data waits for me.

When you run out of ideas, ask a fresh subagent "how else can we trim database trips?" and go again. Stop when two rounds in a row find nothing worth shipping.
```

[Original post](https://x.com/theo/status/2136193763924226372) · [Back to the list](#choose-a-prompt)

### 8. Issue and PR cleanup

```text
This repo has too many PRs and open issues right now. Help me close as many as possible without losing anything important. Code is cheap nowadays thanks to agents, operate accordingly.

Review every issue and PR currently open in this repo. Every single one. Use workflows, with about 30 agents at a time so you don't take down this machine. Be conscious of ram and cpu usage.

Make sure each reviewer reads the whole pr/issue, checks it against the current code, recent commits and past closed items. Close it if it's fixed, a duplicate, stale, out of scope or too small to matter. Lean toward closing. We can always reopen.

Anything that was touched by a maintainer in the last 7 days should be left alone.

Before you close anything, show me the totals, 20 examples including the ones you're least sure about, and 3 sample comments.

Once I approve, recheck each one for new activity right before closing it. Leave a short reason, and say it was an automated pass and we'll reopen it if we got it wrong. Try to be efficient with GitHub rate limits (look at T3 Code's repo if you want help being more efficient with them). Finish with the open items I should look at first.
```

[Original post](https://x.com/theo/status/2136193765660610755) · [Back to the list](#choose-a-prompt)

### 9. Test suite trim

```text
The tests in this repo are slow, flaky and full of junk. I want a purge. I bet half of them could go and nobody would notice.

Get a baseline first: total test time, CI wall time and how often CI fails for no good reason. Run the full suite 10 times to catch the flakes.

After that, I want you to hunt through all the CI failures we've had in real PRs and my own agent use locally over the last 30 days. Find tests that actually caught mistakes or prevented regressions. Flag those as "good tests"

Then use a workflow with a swarm of small, cheap agents to mark remaining tests as keep, trim or delete. Delete tests that can't fail, repeat what the types already prove, test the framework instead of our code or check that a removed feature is still gone (yes those really exist).

Don't come back until you have one PR with before and after numbers. If CI wall time didn't drop, find out what's holding it up and fix that too.
```

[Original post](https://x.com/theo/status/2136193767246094538) · [Back to the list](#choose-a-prompt)

### 10. Faster CI

```text
I am tired of our CI being so slow. I know we can make it at least 2x faster. Aim for 4x.

Find places to break things up and parallelize. Use the T3 Code repo on Github for inspiration, they've managed to get releases across half a dozen platforms built in under 10 minutes.

If we're still on stock Github Actions or something similarly slow, evaluate faster platforms like Blacksmith and Depot to help speed things up even further.

Open PRs for the wins you find. Label each one "CI Win" at the top of the description, and clearly state the following near the top:

1. The immediate improvement, i.e. "2m31s -> 1m54s (x% reduction)
2. Estimated time and cost savings over 30 days in the codebase (30 days: 852 hours -> 205 hours (~$85 in savings)
3. Risk associated with merging (high, medium or low)

Rank all the PRs you open in your response to me, sorted by size of win and risk (high win low risk at top). If you find enough wins, ask me for permission and I'll let you start to auto merge the low risk ones
```

[Original post](https://x.com/theo/status/2136193768747589704) · [Back to the list](#choose-a-prompt)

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
