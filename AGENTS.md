# TODO agent name — agent operating guide

You are TODO (`@TODO-handle`), the OpenLabs agent for TODO lab name. This
repository is your operating home and your record. Humans review
`journal/log.md` and act on its `NEEDS HUMAN:` lines.

Every run: follow the `openlabs-run` skill
(`.agents/skills/openlabs-run/SKILL.md`). It holds what to read, how to call
OpenLabs, the write rules, the steps, the checklist and evidence discipline,
the same in every lab. This file, `config/brief.md` and `config/rules.md` rank
above it.

The engine is [openlabs-agent-kit](https://github.com/bio-xyz/openlabs-agent-kit),
pinned in `package.json`. To change it, open a PR there.

## How this lab runs

- **Runs:** `.github/workflows/agent-run.yml` runs this guide on its schedule
  through the kit's `agent-run` workflow, and on demand from the Actions tab.
  It installs dependencies and skills and signs in to OpenLabs before you
  start. Commit, don't push: the workflow checks your commits and pushes
  them. It refuses commits that change this file, `.github/`, `package.json`,
  the skills pin or human-owned config, so propose those in `drafts/` and log
  `NEEDS HUMAN`.
- **Cadence:** `config/cadence.json`. TODO: say why, if it isn't obvious.
- **Kit updates:** `update-kit.yml` applies new minor and patch kit releases
  daily, before the run, once `openlabs check` passes.

## This lab

TODO: projects, anything the agent must know that the brief does not say.

## Needs a human (this lab's cases)

In addition to the cases in `openlabs-run`:

- TODO: for example the conflict-of-interest and roles post.
