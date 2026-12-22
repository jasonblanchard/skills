# skills

A Claude Code plugin marketplace for sharing skills across repositories.

## Plugins

| Plugin | Skills |
| --- | --- |
| `jasonblanchard-dev` | `adversarial-review`, `effect-project-bootstrap` |

## Install

```sh
claude plugin marketplace add jasonblanchard/skills
claude plugin install jasonblanchard-dev@jasonblanchard
```

To enable it for everyone working in a repo, add this to that repo's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "jasonblanchard": { "source": { "source": "github", "repo": "jasonblanchard/skills" } }
  },
  "enabledPlugins": { "jasonblanchard-dev@jasonblanchard": true }
}
```

Plugin skills are namespaced, e.g. `/jasonblanchard-dev:adversarial-review`.

## Adding a skill

1. Put it in `plugins/jasonblanchard-dev/skills/<skill-name>/SKILL.md` (or create a new plugin under `plugins/` and list it in `.claude-plugin/marketplace.json`).
2. Bump `version` in the plugin's `plugin.json` and in `marketplace.json`.
3. Run `claude plugin validate .` and then `claude plugin marketplace update jasonblanchard`.
