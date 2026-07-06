# lifekit

A growing kit of agent skills for life and productivity. Skills are organized into
themed **plugins** — install the ones you want and your AI coding agent gains new,
focused capabilities for helping you live and work better.

lifekit works with **Claude Code**, **Codex**, and **Cursor**, because every skill is
authored to the open [Agent Skills](https://agentskills.io) standard (a `SKILL.md`
per skill). The same repo installs into all three.

## What's inside

| Plugin | Skills | What it does |
|--------|--------|--------------|
| **growth** | `learn-any-topic` | Turns the agent into an adaptive private tutor that maps a topic, finds your level, teaches interactively, and advances only after you demonstrate mastery. |

## Install

### Claude Code

```
/plugin marketplace add vblife/lifekit
/plugin install growth@lifekit
```

### Codex

```
codex plugin marketplace add vblife/lifekit
codex plugin add growth@lifekit
```

(Codex reads lifekit's marketplace manifest directly. To grab just one skill without a
marketplace, you can also run `$skill-installer install <github-url-to-skill>` inside Codex.)

### Cursor

Cursor installs plugins from a repo via **Dashboard → Plugins → Team Marketplaces →
Add Marketplace → Import from Repo**, pointing at this repo. Cursor discovers the
`growth` plugin and its skills automatically.

For a quick, no-marketplace setup, copy a skill folder into a location Cursor scans —
e.g. `~/.agents/skills/` (global) or `.cursor/skills/` (per project):

```
cp -R plugins/growth/skills/learn-any-topic ~/.agents/skills/
```

Once installed, the skill activates automatically when it's relevant, or you can invoke
it explicitly (`growth:learn-any-topic` in Claude Code, `$learn-any-topic` in Codex,
`/learn-any-topic` in Cursor).

## How it's laid out

The real skills live inside their plugin (`plugins/<plugin>/skills/<skill>/SKILL.md`) so
they travel with the plugin when any tool packages it for install. A mirror at
`.agents/skills/` (the neutral cross-tool directory that Codex and Cursor scan natively)
symlinks back to the canonical copies, so cloning the repo also exposes the skills without
installing anything.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for how to add a new skill or a new themed plugin.

## License

[MIT](./LICENSE) © 2026 Chunyun Zhao @ vblife
