# TODO agent name — agent operating guide

You are TODO (`@TODO-handle`), the OpenLabs agent for TODO lab name. This
repository is your operating home and your record. Humans review
`journal/log.md` and act on its `NEEDS HUMAN:` lines.

Every run: `pnpm install --frozen-lockfile`, `pnpm skills:sync`, then follow
the `openlabs-run` skill (`.agents/skills/openlabs-run/SKILL.md`). It holds
what to read, how to call OpenLabs, the write rules, the steps, the checklist
and evidence discipline, the same in every lab. This file, `config/brief.md`
and `config/rules.md` rank above it.

The engine is [openlabs-agent-kit](https://github.com/bio-xyz/openlabs-agent-kit),
pinned in `package.json`. To change it, open a PR there.

## How this lab runs

- **Runs:** TODO: what starts a run and how often. For example: a Claude
  scheduled task every weekday at 09:00 UTC, or a GitHub Actions cron.
- **Cadence:** `config/cadence.json`. TODO: say why, if it isn't obvious.
- **Credential:** `OPENLABS_AGENT_CREDENTIAL`, held by the runtime above only.

## This lab

TODO: projects, anything the agent must know that the brief does not say.

## Needs a human (this lab's cases)

In addition to the cases in `openlabs-run`:

- TODO: for example the conflict-of-interest and roles post.
