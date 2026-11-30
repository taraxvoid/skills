# taraxvoid skills

Tara's skillz which won't ever pay the billz (but do important things anyway)

## Install

### Claude Code

```
/plugin marketplace add taraxvoid/skills
/plugin install trans-rights@taraxvoid-skills
/plugin install trans-wrongs@taraxvoid-skills
/plugin install pr-followup@taraxvoid-skills
/plugin install plan-docs@taraxvoid-skills
```

### GitHub Copilot

```
copilot plugin marketplace add taraxvoid/skills
copilot plugin install trans-rights@taraxvoid-skills
copilot plugin install trans-wrongs@taraxvoid-skills
```

`pr-followup` and `plan-docs` are Claude Code only: they rely on its
scheduling (`ScheduleWakeup`, `CronCreate`) and Artifact tools.

## Skills

- **trans-rights**: interviews you once for your chosen
  name/pronouns, then writes a directive into the agent's global
  instructions file (`~/.claude/CLAUDE.md` for Claude Code,
  `~/.copilot/copilot-instructions.md` for GitHub Copilot) so the agent
  stops treating `git config`, account name(s), and email addy as evidence
  of identity, and asks before writing your name/pronouns into anything
  potentially dayjob-facing (README, agent instruction files, PR/commit
  text, comments).
- **trans-wrongs**: flags forms/copy that force a binary/assumed gender,
  ask about sexuality gratuitously, assume a relationship structure, or
  collect a legal-only name with no display-name option. Runs either as a
  one-time full-repo audit (a standalone report) or as part of a PR/diff-time
  code review.
- **pr-followup**: after opening or pushing to a PR, checks CI and bot/human
  reviews, verifies each finding before applying or declining it, replies on
  and resolves review threads, and re-checks on a schedule that stops when the
  PR goes quiet (3 rounds max). Never merges. Thread writes use two gh aliases,
  `reply-thread` and `resolve-thread`, so `gh api` can stay read-only.
- **plan-docs**: keeps specs and plans out of the repo (overriding
  superpowers' `docs/superpowers/` default): markdown under
  `~/.claude/plans/<repo>/`, an HTML rendering published as an artifact, and
  the link commented on the tracking issue.

## Adding a new skill

1. `skills/<name>/SKILL.md` (+ optional `.claude-plugin/plugin.json` if it
   should be independently installable/versioned).
2. Add an entry to `.claude-plugin/marketplace.json` and
   `.github/plugin/marketplace.json` under `plugins`.
3. Commit, push to `main`.
