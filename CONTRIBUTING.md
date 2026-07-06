# Contributing to lifekit

The playbook for growing the kit. lifekit targets three tools (Claude Code, Codex,
Cursor) from one repo, using the open Agent Skills standard.

## Layout

```
lifekit/
├── .claude-plugin/
│   └── marketplace.json          # marketplace for Claude Code (Codex reads this too)
├── .cursor-plugin/
│   └── marketplace.json          # marketplace for Cursor
├── .agents/skills/
│   └── <skill> -> ../../plugins/<plugin>/skills/<skill>   # symlinks (cross-tool native scan)
└── plugins/
    └── growth/
        ├── .claude-plugin/plugin.json    # plugin manifest (Claude Code + Codex)
        ├── .cursor-plugin/plugin.json    # plugin manifest (Cursor)
        └── skills/
            └── learn-any-topic/
                └── SKILL.md              # the REAL skill lives here
```

**Why the skill lives inside the plugin (not in `.agents/skills/`):** every tool packages
just the plugin directory when installing, so a skill referenced from outside it gets
left behind. The canonical copy sits in `plugins/<plugin>/skills/`; `.agents/skills/`
holds *symlinks pointing in*, which resolve for anyone who clones the repo. (This was
verified empirically — an out-of-plugin skill installs empty on Codex.)

Also: `.claude-plugin/` and `.cursor-plugin/` hold **only** their manifests. Everything
else (`skills/`, etc.) sits at the plugin root.

## Add a skill to an existing plugin

1. Create `plugins/<plugin>/skills/<skill-name>/SKILL.md`:

   ```markdown
   ---
   name: <skill-name>
   description: Use this skill when ... (be specific about WHEN it should trigger)
   ---

   # Skill Title
   ...
   ```

   `name` must match the skill's directory name; `description` is what every tool uses to
   decide when to activate the skill.

2. Add the cross-tool symlink so clone/native-scan users get it:

   ```
   ln -s ../../plugins/<plugin>/skills/<skill-name> .agents/skills/<skill-name>
   ```

3. Done — `skills/` is auto-discovered by all three tools; no manifest edit needed.

Invocation: `<plugin>:<skill-name>` (Claude Code), `$<skill-name>` (Codex),
`/<skill-name>` (Cursor).

## Add a new themed plugin

1. Create the plugin with both manifests and a `skills/` dir:

   ```
   plugins/<plugin>/.claude-plugin/plugin.json
   plugins/<plugin>/.cursor-plugin/plugin.json
   plugins/<plugin>/skills/
   ```

   Both manifests only require `name` (kebab-case); mirror the metadata from `growth` for
   consistency (`version`, `description`, `author`, `repository`, `license`, `keywords`).

2. Register the plugin in **both** marketplace manifests:

   - `.claude-plugin/marketplace.json` — add an entry with `"source": "./plugins/<plugin>"`.
     (Use the explicit path; a `pluginRoot` prefix is *not* applied to a `./`-prefixed source.)
   - `.cursor-plugin/marketplace.json` — add an entry with `"source": "plugins/<plugin>"`.

## Naming

Marketplace, plugin, and skill names are all **kebab-case** (lowercase letters, digits,
hyphens).

## Validate

```
claude plugin validate .            # marketplace + plugin manifests
```

To smoke-test an install without touching your real config, point the tool at an isolated
config dir and install from the local path:

```
CLAUDE_CONFIG_DIR=$(mktemp -d) claude plugin marketplace add "$PWD" && \
CLAUDE_CONFIG_DIR=$(mktemp -d) claude plugin install growth@lifekit   # then `claude plugin details growth`

CODEX_HOME=$(mktemp -d) codex plugin marketplace add "$PWD"           # then `codex plugin add growth@lifekit`
```
