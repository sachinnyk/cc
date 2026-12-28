# Notes: how Boris Cherny uses Claude Code (December 2026)

- **Source:** https://x.com/bcherny/status/2135821781680509089
- **Author:** Boris Cherny (@bcherny), creator of Claude Code
- **Posted:** 23 December 2026, as a 14-post thread (intro, 12 tips, closing)
- **About this file:** a paraphrased summary, not a transcript. Read through a Thread Reader unroll, not X itself. Commands, paths and setting names are kept as given. The thread's images and video are not covered.

## Context

The product and the models have both changed a lot since the author last described their setup, so the thread is an updated account of their daily workflow.

## The 12 tips

### 1. Work in Projects, with Tag for the rest
- Roughly 95% of the author's work happens in Projects and 5% in Tag (Claude in Slack).
- This replaced a setup of many terminal tabs, each on its own checkout of the same repo.
- They run a few projects at a time, each with a large task. Claude coordinates subagents and comes back only when it needs input.
- They rarely use the CLI now, though many of their colleagues still prefer it.
- **To try it:** create a project from the Code tab in the Claude desktop app.

### 2. Run everything in the cloud
- Problems with running locally: the laptop has to stay open, checkouts and old git worktrees need upkeep, and parallel `tsc` runs crashed the machine.
- The author moved all their work to the cloud about six months ago, so sessions can run unattended for anything from hours to weeks.
- Local sessions are now only for jobs about the machine itself, such as diagnosing wifi or freeing disk space.

### 3. Use auto mode for everything
- Auto mode replaces approving each command by hand: a second Claude judges whether each tool call should be allowed.
- It is included with all plans at no extra cost.
- If it blocks something it shouldn't, run `/permissions` to allow that action once or permanently.

### 4. Give Claude a way to check its work
- Claude needs to be able to test end to end. Options by project type:
  - iOS app: the simulator in the Claude desktop app
  - Website: the Claude Chrome extension
  - Service: a Docker container running it
- The recommended way is a skill named `verify` in the relevant `.claude/skills/` folder.
- A repo can have several, including nested ones. Claude picks the one that applies.

### 5. Hand recurring maintenance to routines
- Routines run scheduled work without check-ins. The author runs theirs weekly for:
  - deleting dead code
  - fuzzing the app for crashes
  - inlining experiments that have shipped
  - fixing flaky tests
  - speeding up CI
  - reducing bundle size
  - keeping docs current
- **To start one:** ask Claude or Tag. The prompt doesn't need to be long or polished.

### 6. Prompt at a high level
- Older models needed step-by-step instructions. Current ones do better with the kind of brief you'd give a coworker.
- **Weaker:** scripting the process, for example which folder to audit, how many times to run each test, where to log results, and when to report back for approval.
- **Stronger:** stating the outcome (fix the root causes of flaky tests), the data source (CI), the thoroughness expected, and the cadence (weekly).

### 7. Connect your tools and MCPs
- When Claude makes a wrong call, missing context is often the reason. Ask what it would have needed to know.
- The author keeps MCPs available in every session, including GitHub, Datadog, Slack, BigQuery and Google Docs.
- They are configured in the settings on claude.ai/code, under plugins.

### 8. Document principles and threat models in the repo
- The author is experimenting with three files that share principles between people and Claude:
  - `docs/PRODUCT.md`
  - `docs/DESIGN.md`
  - `docs/SECURITY.md`
- Threat models matter most. Without one, Claude can be too conservative. Writing down which security risks you care about leads to better decisions.

### 9. Automate code review and approvals
- At Anthropic, Claude does most code reviews, PR approvals and "stewarding", meaning fixing tests and builds and resolving review comments until a PR can land.
- The author says this cuts the review load and improves quality.
- **In a session:** `/code-review medium`, or a lower effort level for a faster, cheaper pass.
- The author runs all their reviews in CI. Others run them in their session.

### 10. Use Claude for optimization
- The author has found Claude very good at this since Opus 4.8, for CI time, bundle size and product performance.
- It works best with tip 4, so Claude can profile and test its own changes.
- Give it a measurable target and let it iterate. The author's examples:
  - get 90th percentile CI time under 5 minutes, then keep tuning weekly
  - get a page to load in under 500 ms after a specific button click

### 11. Ask for explanatory artifacts and videos
- For unfamiliar codebases or complex systems, the author asks for interactive artifacts and videos, then follows up with questions about tradeoffs.
- They compare it to working through a design with someone at a whiteboard.
- They also include these in code reviews and design discussions.

### 12. Ask for things that seem too hard
- Many people still give models the size of task they gave them when they first started. Scale up as the models improve:
  - keep the whole test suite healthy, not just fix one test
  - watch the feedback queue, and fix and verify each bug
  - design and build a whole system, with you involved in the key architecture decisions
- The author contrasts what Opus 5.6 can take on with the small tasks suited to Opus 4.
- If something doesn't work yet, try again in a month or two.

## Quick reference

| Item | Use |
| --- | --- |
| `/permissions` | Allow something auto mode blocked |
| `/code-review medium` | Review in the current session |
| `.claude/skills/` + a `verify` skill | Teach Claude to test its own work |
| `docs/PRODUCT.md`, `docs/DESIGN.md`, `docs/SECURITY.md` | Shared principles and threat model |
