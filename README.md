# skills

A Claude Code plugin marketplace for sharing skills across repositories.

## Plugins

| Plugin | Skills |
| --- | --- |
| `dev` | `adversarial-review`, `effect-project-bootstrap` |

## Install

```sh
# from a local checkout
claude plugin marketplace add ~/projects/skills
# or, once pushed, from GitHub
claude plugin marketplace add <owner>/skills

claude plugin install dev@skills
```

To enable it for everyone working in a repo, add this to that repo's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "skills": { "source": { "source": "github", "repo": "<owner>/skills" } }
  },
  "enabledPlugins": { "dev@skills": true }
}
```

Plugin skills are namespaced, e.g. `/dev:adversarial-review`.

## Adding a skill

1. Put it in `plugins/dev/skills/<skill-name>/SKILL.md` (or create a new plugin under `plugins/` and list it in `.claude-plugin/marketplace.json`).
2. Bump `version` in the plugin's `plugin.json` and in `marketplace.json`.
3. Run `claude plugin validate .` and then `claude plugin marketplace update skills`.
