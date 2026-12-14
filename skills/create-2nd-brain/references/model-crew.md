# A Claude Code crew: one planner, cheaper workers, a checker

Use this when someone works in Claude Code and wants one job split across agents: a strong model plans, cheaper models do the legwork, and a checker signs off. Reels sell it as "god mode" with "up to 90% fewer tokens". The setup is real and documented. The savings claim needs the honest version below.

## The setup

1. **Planner = the main session.** `/model opus`, then `/effort high` (or `xhigh` for heavy planning). Effort levels are low, medium, high, xhigh and max. `max` only lasts for the session.
2. **Workers = subagents.** Markdown files in `.claude/agents/` (this project) or `~/.claude/agents/` (every project). The frontmatter takes `name`, `description`, `model` (`haiku`, `sonnet`, `opus`, `fable`, `inherit` or a full model ID) and `tools`. Leave out `model` and the subagent runs on the same model as the session that started it.
   - **researcher**: `model: haiku`, tools `Read, Grep, Glob, WebFetch, WebSearch`. Finds facts and sources and never writes the final output.
   - **builder**: `model: sonnet`. Does one scoped task. Use `haiku` only for narrow, mechanical work like renaming or reformatting.
   - **checker**: `model: haiku` or `sonnet`, read-only tools. Returns PASS or FAIL against the "done means" line, with reasons.
   Give the researcher and checker a `tools` line. Without one, a subagent gets every tool subagents can use, so a cheap model can edit or delete files it only needed to read.
3. **Crew rules in `CLAUDE.md`:** write the goal at the top of `plans/<date>-<slug>.md`. Research goes to the researcher, building to the builder, and every finished piece to the checker. A FAIL goes back to the builder with the reasons. After two FAILs, stop and ask the owner.
4. **Shared memory:** every agent reads the brain from step 4 of SKILL.md first. A notes-app page, a Claude Project or a local `BRAIN.md` does this job. A paid memory service is optional.

## What it really costs

- **Per token, cheap models are much cheaper.** In December 2026, Haiku 5.5 costs $0.10 in and $0.50 out per million tokens for prompts up to 100K tokens, against $4 and $20 for Opus 5.5. That's 40x. Above 100K tokens it's 8x. Check https://platform.claude.com/docs/en/about-claude/pricing before quoting it.
- **Total tokens usually go up.** Anthropic measured its multi-agent research system at about 15x the tokens of a chat (https://www.anthropic.com/engineering/multi-agent-research-system). It works because it spends more, and every subagent starts fresh and re-reads what it needs. A crew saves money only when the cheap workers do reading and checking that the expensive model would otherwise do itself.
- **On a Pro or Max plan** the cost shows up on the usage meter. Same logic.
- **Fit:** Anthropic says multi-agent shines on wide, parallel research and fits poorly when every agent needs the same context, which covers most coding. That system used an Opus lead with Sonnet subagents. Haiku wasn't in it.

## Auto-compact

Claude Code compacts a long conversation into a summary so it can keep going. On the 1M-token models (Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable) the default window is already 400K, so it compacts near 367K tokens, a bit under 40% of 1M. To change it: `/autocompact 500k` (100K minimum), `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, or `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` as a percentage in `settings.json` under `env` (it can only make compaction earlier). Between phases of one job run `/compact` with a note on what to keep, and between unrelated jobs run `/clear`.

## Teaching note

Good exercise for students who already have a team: run the same job once in a single session and once with the crew, and compare quality, time and the usage meter. Most will find the crew wins on research-heavy jobs and loses on small edits.
