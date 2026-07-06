# Contributing to lifekit

This is the playbook for growing the kit. Two common tasks: adding a skill to an
existing plugin, and adding a whole new themed plugin.

## Layout

```
lifekit/
├── .claude-plugin/
│   └── marketplace.json          # the marketplace; lists every plugin
└── plugins/
    └── growth/
        ├── .claude-plugin/
        │   └── plugin.json        # plugin manifest (the ONLY file in .claude-plugin/)
        └── skills/
            └── learn-any-topic/
                └── SKILL.md        # one directory per skill
```

Rule: `.claude-plugin/` holds **only** its manifest. `skills/` lives at the plugin
root.

## Add a skill to an existing plugin

1. Create `plugins/<plugin>/skills/<skill-name>/SKILL.md`.
2. Give it valid frontmatter:

   ```markdown
   ---
   name: <skill-name>
   description: Use this skill when ... (be specific about WHEN it should trigger)
   ---

   # Skill Title
   ...
   ```

   - `name` must match the skill's directory name.
   - `description` is what Claude uses to decide when to activate the skill — make
     it concrete about the triggering situation.
3. That's it — `skills/` is auto-discovered. No manifest edit needed.

The skill is invoked as `<plugin>:<skill-name>`.

## Add a new themed plugin

1. Create the plugin directory and manifest:

   ```
   plugins/<plugin>/.claude-plugin/plugin.json
   plugins/<plugin>/skills/            # add skills here
   ```

   Minimal `plugin.json`:

   ```json
   {
     "$schema": "https://json.schemastore.org/claude-code-plugin-manifest.json",
     "name": "<plugin>",
     "displayName": "<Display Name>",
     "version": "0.1.0",
     "description": "...",
     "author": { "name": "Chunyun Zhao" },
     "repository": "https://github.com/vblife/lifekit",
     "license": "MIT"
   }
   ```

2. Register it in `.claude-plugin/marketplace.json` under `plugins`:

   ```json
   {
     "name": "<plugin>",
     "source": "./<plugin>",
     "displayName": "<Display Name>",
     "description": "...",
     "version": "0.1.0",
     "author": { "name": "Chunyun Zhao" },
     "license": "MIT"
   }
   ```

   (`source` is relative to `metadata.pluginRoot`, which is `./plugins`.)

## Naming

Marketplace, plugin, and skill names are all **kebab-case** (lowercase letters,
digits, hyphens).

## Validate before committing

```
claude plugin validate .
```

Add `--strict` to treat warnings as errors.
