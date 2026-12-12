# TJentic standards

Standards for developing TJentic's own repositories, such as `tjentic`, `tjshell` and `voice`, published as the `tjentic` plugin for Claude Code and Codex.

```mermaid
---
config:
  markdownAutoWrap: false
  flowchart:
    wrappingWidth: 400
---
flowchart TB
    maintainer(["Maintainer"]):::outside
    subgraph boundary["tjentic-standards"]
        plugin["tjentic plugin"]:::inside
        ci["Plugin check"]:::inside
    end
    marketplace["tjentic/marketplace"]:::outside
    repos[("TJentic's repositories")]:::outside
    clients["Claude Code and Codex"]:::outside

    maintainer -->|"1 writes a skill"| plugin
    ci -->|"2 checks it"| plugin
    marketplace -->|"3 pins a commit"| plugin
    repos -->|"4 select<br>tjentic@tjentic"| marketplace
    clients -->|"5 load its skills"| plugin

    classDef inside fill:#1F6FEB,stroke:#0B3D91,color:#FFFFFF
    classDef outside fill:#F2CC60,stroke:#9A6700,color:#1F2328
```

| # | What moves |
| --- | --- |
| 1 | A maintainer adds or changes a skill under plugins/tjentic/ |
| 2 | plugin-template's check runs on every pull request |
| 3 | The marketplace pins the commit every session installs |
| 4 | Only TJentic's own repositories select the plugin, in their client settings |
| 5 | Claude Code and Codex, plain or under tj, load the pinned skills in those repositories |

<details>
<summary>Diagram spec</summary>

```toml
kind = "boundary"
name = "tjentic-standards"
inside.plugin = { name = "tjentic plugin" }
inside.ci = { name = "Plugin check" }
outside.maintainer = { name = "Maintainer", kind = "person" }
outside.marketplace = { name = "tjentic/marketplace" }
outside.repos = { name = "TJentic's repositories", kind = "store" }
outside.clients = { name = "Claude Code and Codex" }
moves = [
    { source = "maintainer", target = "plugin", what = "writes a skill", detail = "A maintainer adds or changes a skill under plugins/tjentic/" },
    { source = "ci", target = "plugin", what = "checks it", detail = "plugin-template's check runs on every pull request" },
    { source = "marketplace", target = "plugin", what = "pins a commit", detail = "The marketplace pins the commit every session installs" },
    { source = "repos", target = "marketplace", what = "select tjentic@tjentic", detail = "Only TJentic's own repositories select the plugin, in their client settings" },
    { source = "clients", target = "plugin", what = "load its skills", detail = "Claude Code and Codex, plain or under tj, load the pinned skills in those repositories" },
]
```

</details>

## Using the standards

Only TJentic's own repositories select the plugin. TJ itself works without it and never names it.

Each standard lives in full in the skill that applies it, so invoking the skill loads the whole rule.

| Skill | What it covers |
| --- | --- |
| [`tjentic:mistakes`](plugins/tjentic/skills/tasks/mistakes/SKILL.md) | Task: tracing a mistake in TJentic development to a skill's rule, its wording, its description, its loading or a step TJ should enforce, and routing each fix |

### Load the standards in an agent session

Every tjentic plugin is installed from one marketplace, `tjentic/marketplace`, as `<name>@tjentic`, at the commit it pins. This repository publishes no marketplace of its own. Once `tjentic` is listed in the marketplace's [`plugins.toml`](https://github.com/tjentic/marketplace/blob/main/plugins.toml), a TJentic repository selects it with `repo-standards apply . --select tjentic` from [plugin-template](https://github.com/tjentic/plugin-template#set-up-a-repository), and every `tj claude` or `tj codex` session there loads it.

## Layout

The one plugin, `tjentic`, lives at `plugins/tjentic/` and keeps its skills in `skills/conventions/<name>/SKILL.md` and `skills/tasks/<name>/SKILL.md`. Both manifests, `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`, list the folders it uses. [plugin-template](https://github.com/tjentic/plugin-template#how-a-publisher-is-laid-out) documents the structure and checks it in CI.

## Contributing

Read [AGENTS.md](AGENTS.md).
