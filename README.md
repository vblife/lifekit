# lifekit

A growing kit of [Claude Code](https://code.claude.com) agent skills for life and
productivity. Skills are organized into themed **plugins** — install the ones you
want and Claude Code gains new, focused capabilities for helping you live and work
better.

`lifekit` is a Claude Code **plugin marketplace**: add it once, then install any of
its plugins.

## Install

```
/plugin marketplace add vblife/lifekit
/plugin install growth@lifekit
```

That's it. The plugin's skills activate automatically when they're relevant to what
you're doing.

## What's inside

| Plugin | Skills | What it does |
|--------|--------|--------------|
| **growth** | `learn-any-topic` | Turns Claude into an adaptive private tutor that maps a topic, finds your level, teaches interactively, and advances only after you demonstrate mastery. |

Invoke a skill directly with its namespace, e.g. `growth:learn-any-topic`, or just
describe what you want to learn and the skill triggers on its own.

## Philosophy

Each skill targets one real thing that makes life or work better, and does it well.
The kit grows over time — new skills join existing themed plugins, and new themes
(focus, health, finance, …) become new plugins.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for how to add a new skill or a new themed
plugin.

## Roadmap

- More themed plugins beyond `growth`.
- Possible cross-tool support (Codex, Cursor) via a generator that emits their
  native config formats from the same skill sources. Claude Code is the focus today.

## License

[MIT](./LICENSE) © 2026 Chunyun Zhao @ vblife
