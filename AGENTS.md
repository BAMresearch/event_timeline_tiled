# event-timeline-tiled Contributor and Coding-Agent Instructions

These repository-wide instructions apply to human contributors and automated
coding agents. More specific instructions in a nested `AGENTS.md` take
precedence for files below that location.

Status: prototype. The plan is [`docs/design/plan.md`](docs/design/plan.md);
the rules for working here, its boundaries and contracts are in
[`.agents/skills/project/SKILL.md`](.agents/skills/project/SKILL.md).

<!-- agent-baseline: start (written by BAMresearch/agent-baseline's install script; edit outside these markers) -->
## Shared skills

This repository takes the maintainer's shared agent skills from
[BAMresearch/agent-baseline](https://github.com/BAMresearch/agent-baseline),
in `.agents/skills/` (also reachable as `.claude/skills/`). Before the first
change, read `.agents/skills/guidelines/SKILL.md` and
`.agents/skills/project/SKILL.md`. The other skills in `.agents/skills/`
say in their descriptions when they apply; a skill the shared skills name
that is not installed here does not apply. The rules in this file and in
the `project` skill win where they say more.
<!-- agent-baseline: end -->
