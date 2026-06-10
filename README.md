# WJP Claude Plugins

Internal **Claude Code** plugin marketplace for the World Justice Project.
It distributes WJP skills (starting with brand styling) so the whole team can
install them once and receive updates automatically.

> Marketplace name: **`wjp`** · Plugin: **`wjp-design`** · Repo: `worldjusticeproject-org/claude-plugins`

---

## Install (for teammates on Claude Code)

```bash
# 1. Add the marketplace (one time)
/plugin marketplace add worldjusticeproject-org/claude-plugins

# 2. Install the design plugin
/plugin install wjp-design@wjp
```

From then on the skills activate **automatically** whenever a task is
WJP-related — e.g. "apply the WJP style to this dashboard" or "make this chart on
brand" — based on each skill's description. You can also trigger a skill manually,
namespaced by the plugin: `/wjp-design:wjp-brand`.

### Getting updates

```bash
/plugin marketplace update wjp
```

Plugins here are not version-pinned, so every new commit counts as a new version
and updates propagate without extra steps.

### Auto-install for the team (optional)

If your team shares a working repository, add this to that repo's
`.claude/settings.json` so teammates are prompted to install everything when they
trust the folder:

```json
{
  "extraKnownMarketplaces": {
    "wjp": {
      "source": { "source": "github", "repo": "worldjusticeproject-org/claude-plugins" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "wjp-design@wjp": true
  }
}
```

---

## What's included

The `wjp-design` plugin currently contains:

| Skill | What it does |
|-------|--------------|
| `wjp-brand` | WJP visual identity — brand colors, Inter Tight typography, logo usage, and ROLI data-visualization conventions. |

Planned additions (same plugin, same `wjp-` naming convention): `wjp-charts`,
`wjp-reports`, `wjp-slides`, `wjp-social`.

---

## Repository structure

```
claude-plugins/
├── .claude-plugin/
│   └── marketplace.json              # the catalog (lists all plugins)
└── plugins/
    └── wjp-design/                   # the plugin
        ├── .claude-plugin/
        │   └── plugin.json
        └── skills/
            └── wjp-brand/            # a skill
                ├── SKILL.md
                ├── references/       # colors, typography, charts
                └── assets/           # logos + CSS tokens
```

---

## Adding a new skill later

1. Create a new skill folder under the plugin's `skills/` directory:

   ```
   plugins/wjp-design/skills/wjp-charts/
   └── SKILL.md
   ```

   Keep the `wjp-` prefix so each skill is self-identifying when used standalone
   on Claude.ai. Keep each skill self-contained: its `references/` and `assets/`
   must live **inside** the skill folder (plugins are copied to a cache on
   install, so paths pointing outside won't resolve).

2. No `marketplace.json` change is needed — the plugin auto-discovers any skill
   under `skills/`. Just commit and push, and teammates get it with
   `/plugin marketplace update wjp`.

---

## Validate before pushing

From the repo root:

```bash
claude plugin validate .
```

---

## Note for non–Claude Code users (regular Claude.ai)

This marketplace only works in **Claude Code**. Teammates on regular Claude.ai
can't install from here. For them, share the **skill folder** (e.g. `wjp-brand`)
as a ZIP — just the folder with `SKILL.md`, `references/`, and `assets/`, without
the plugin wrapper — and each person uploads it under
**Customize > Skills > + > Create skill > Upload a skill**. Same skill, different
packaging.
