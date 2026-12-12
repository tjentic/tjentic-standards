# Working on TJentic standards

This repository holds the standards for developing TJentic's own repositories, which only those repositories select. Read [README.md](README.md).

Put a rule here only when it holds for developing TJentic and not elsewhere: a rule for any repository belongs in the publisher that owns its subject, as [template:plugin-scope](https://github.com/tjentic/plugin-template/blob/main/plugins/template/skills/conventions/plugin-scope/SKILL.md) says. Anything deterministic, or that changes how the agent runs, belongs in TJ's code in [tjentic/tjentic](https://github.com/tjentic/tjentic), not in a skill.

Write each convention in full in the skill that applies it, `plugins/tjentic/skills/conventions/<name>/SKILL.md`, opening with `Owns …` and ending with a `Check` section. A procedure that needs judgement goes in `skills/tasks/<name>/`. Write each rule as [template:writing](https://github.com/tjentic/plugin-template/blob/main/plugins/template/skills/conventions/writing/SKILL.md) says. Both manifests list the skill folders the plugin uses. Follow the [documentation conventions](https://github.com/tjentic/documentation-standards) when writing prose.

There is no build. CI runs the [plugin-template check](https://github.com/tjentic/plugin-template) on the plugin. To run it locally, check out plugin-template at the commit pinned in [`.github/workflows/skills.yml`](.github/workflows/skills.yml), then from that checkout:

```sh
uv run --locked python plugins/template/skills/tasks/new-skill/scripts/check_skills.py /path/to/tjentic-standards
```

## Merging

Until TJentic merges pull requests itself, agents merge their own once the required checks pass: merge the exact reviewed head whose required checks passed (`gh pr merge <number> --merge --match-head-commit <sha>`), and delete the branch only after the pull request shows `MERGED`. The grant itself is `merge = "agents"` in `.tjentic/config.toml`. Remove this section once TJentic reads that file. Source: Tommy, 2026-11-30.
