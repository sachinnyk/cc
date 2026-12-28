# Notes: how Addy Osmani builds apps with Claude Code (December 2026)

- **Source:** https://x.com/addyosmani/status/2132737146096353512 (X Article, "How I use Claude Code to build apps")
- **Author:** Addy Osmani (@addyosmani)
- **Published:** 15 December 2026
- **About this file:** a condensed summary in different words, grouped by theme and not in the article's order. Read through Thread Reader and fxtwitter, not X itself. Images, the video and most of the sample prompts are not covered.

## The main idea

Give Claude a large goal and a way to test its own work. Each time you have to step in, work out what it was missing (context, a tool, a check) and add that to the setup so the same interruption doesn't happen again.

The running example is a browser snowboarding game Osmani had Claude build.

## Starting a build

- Open with a paragraph on how the finished thing should feel and what matters most. Leave the framework choices to Claude.
- If you can't write that paragraph, have Claude interview you until you can.
- Ask for a screen recording of the result. Claude has to actually use the app to make one.
- Treat the first finished version as a draft and ask for a much better one.

## Making the app testable by Claude

- Build in hooks that let Claude reach any state on demand. The game has seeded randomness, a clock that can be stepped, and an autopilot.
- With those, Claude played 36 full runs headless in about 10 seconds and found a balance bug: two of the four characters could win by holding a single key.
- Put the startup and test steps in a skill named `verify` under `.claude/skills/`. Run it with `/verify` in the terminal, or use the Browser pane on desktop.
- `/goal` sets a finish condition that a second model checks each turn. Say what must stay unchanged, cap the number of turns, and don't let Claude edit the test it is judged by.

## Splitting up the work

| Need | Use |
| --- | --- |
| One coordinator for a long effort | A Claude Project, which delegates to threads |
| A side task that needs the current context | `/subtask` |
| A copy of the conversation to explore from | `/fork` |
| An unbiased review | A fresh subagent with little context, or `/code-review` |
| A broad sweep | Ask for a workflow (on Pro, turn on Dynamic workflows in `/config`) |

- You don't need an elaborate hierarchy of agents.
- If reviews still turn up problems after three rounds, question the approach, not just the code.

## Decisions that need a person

- For matters of taste, ask for a live artifact with the options side by side, then try them yourself.
- For a new app, click through a prototype of the UX before building it.
- Have a person review risky changes, and any pattern that later code will copy.

## Catching bugs that tests miss

- For bugs that depend on the order of events, Claude can write a TLA+ model and run the checker on it.
- In the game, an 18-line model exposed a lost-score bug: pausing during the end-of-run celebration and then restarting. None of the 36 autopilot runs had hit it, and the fix was one line.
- Lean suits properties that must hold for every input. Property tests (fast-check, Hypothesis) are the simpler place to start.

## Running unattended

- Cloud sessions keep going with the laptop closed, and you can reply from a phone. Work that needs your VPN or a simulator can run on your own machine.
- Before you leave it alone: protect the main branch and set up auto mode.
- **Watch out:** the article says cloud threads don't apply your repo's hooks or permission rules. Put required checks in CI and limit which secrets are available.
- Locally, add deny rules for anything irreversible, such as discarding uncommitted changes.
- `/ship` opens a PR, reviews it and works through CI until it is ready to merge.

## Local sessions and worktrees

- Some checks need local hardware. Without a GPU, the cloud rendered too slowly to judge how smooth the game was.
- `claude agents` lists background sessions in the terminal.
- List your dev `.env` in `.worktreeinclude` so new worktrees get it.
- Give each worktree its own port and database.
- Set `worktree.baseRef` to `"head"` to branch from commits you haven't pushed.

## Long sessions and memory

- Leave automatic compaction on. The article puts it at around 400k tokens on 1M-token models.
- The test of a good setup: could a new session pick up from the files on disk alone?
- Code shows what was done but not why, so write the reasons down. Keep a `NOTES.md` with the goal, decisions, dead ends and next steps, and put lasting rules in the root `CLAUDE.md`.
- `/btw` asks a side question, `/rewind` undoes a detour, and `/compact` accepts a note on what to keep.
- If a session has drifted too far, start again with a better opening paragraph.

## Improving the setup over time

- Turn repeated corrections into lint rules. When a bug gets through, have Claude add the check that would have caught it.
- Use `/schedule` for prompts you run regularly.
- Ask Claude to build mods for its own interface, such as one that pauses dangerous commands.
- After a new model ships, run `/doctor prompt-audit` to find instructions you no longer need.

## Try it

Pick something big, describe it in a paragraph, ask for a demo video and let it run overnight. The next day, ask Claude what it would have needed to finish without any follow-up from you.

## Related docs

- https://code.claude.com/docs/en/claude-projects
- https://code.claude.com/docs/en/goal
- https://code.claude.com/docs/en/workflows
- https://code.claude.com/docs/en/worktrees
- https://code.claude.com/docs/en/permissions
- https://code.claude.com/docs/en/ship-command
- https://code.claude.com/docs/en/best-practices

See also: [boris.md](boris.md), which covers many of the same habits.
