# earelin-plugins

A [Claude Code](https://code.claude.com) plugin marketplace — a catalog of custom
plugins you can add to Claude Code and install from.

## Add this marketplace

```
/plugin marketplace add earelin/claude
```

## Available plugins

| Plugin | Description |
| ------ | ----------- |
| [`architecture`](plugins/architecture) | An `architecture-review` skill, a `create-adr` skill for authoring Architecture Decision Records, and an `adr-review` agent for reviewing them. |
| [`backend`](plugins/backend) | A `code-reviewer` agent and a `backend-refactoring` skill for reviewing and refactoring backend changes on the current branch or a pull request, plus a `backend-development` skill that takes one backend task from a user-approved plan through implementation, a review-and-fix loop, and refactoring to a draft pull request. |
| [`devops`](plugins/devops) | A `code-reviewer` agent and a `devops-refactoring` skill for reviewing and refactoring CI/CD pipeline and infrastructure-as-code changes on the current branch or a pull request, plus a `devops-development` skill that takes one devops task from a user-approved plan through implementation, a review-and-fix loop, and refactoring to a draft pull request, without applying or deploying anything. |
| [`frontend`](plugins/frontend) | A `code-reviewer` agent and a `frontend-refactoring` skill for reviewing and refactoring frontend changes on the current branch or a pull request, plus `typescript-unit-test`, `react-component-test`, and `frontend-acceptance-test` skills for writing Vitest and Playwright tests, and a `frontend-development` skill that takes one frontend task from a user-approved plan through implementation, a review-and-fix loop, and refactoring to a draft pull request. |
| [`github`](plugins/github) | Skills for creating and reading GitHub pull requests and issues with the `gh` CLI. |
| [`specs`](plugins/specs) | Skills to author specs, features, and tasks and to distill finished features into ADRs and living docs, plus `specs-review`, `feature-review`, and `task-review` agents to review them, in a traceable SPEC → feature → task flow. |

The `specs`, `architecture`, `backend`, `frontend`, and `devops` plugins depend on `github`, so
installing any of them also installs `github`.

Install a plugin with:

```
/plugin install specs@earelin-plugins
```

Then run `/reload-plugins` (or restart Claude Code) to activate it.

## Repository layout

```
.
├── .claude-plugin/
│   └── marketplace.json      # the marketplace catalog
└── plugins/                  # one directory per installable plugin
    ├── architecture/
    ├── backend/
    ├── devops/
    ├── frontend/
    ├── github/
    └── specs/
```

## Adding a new plugin

1. Create a folder under `plugins/`, e.g. `plugins/my-plugin/`.
2. Add a manifest at `plugins/my-plugin/.claude-plugin/plugin.json` (see
   [`specs`](plugins/specs/.claude-plugin/plugin.json) for a template).
3. Add components in the conventional, auto-discovered locations at the plugin root:
   - `commands/*.md` — slash commands (`/my-plugin:name`)
   - `skills/<name>/SKILL.md` — model-invoked skills (`my-plugin:name`)
   - `agents/*.md` — custom subagents
   - `hooks/hooks.json` — event hooks
   - `.mcp.json` — bundled MCP servers

   Only `plugin.json` belongs inside `.claude-plugin/`; everything else lives at the
   plugin root.
4. Register the plugin in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)
   by adding an entry to the `plugins` array. The `source` is the path from the repo root,
   including the `./plugins/` prefix:

   ```json
   {
     "name": "my-plugin",
     "source": "./plugins/my-plugin",
     "description": "What it does",
     "version": "0.1.0",
     "license": "GPL-3.0"
   }
   ```

See the official docs for the full schema:
- https://code.claude.com/docs/en/plugin-marketplaces
- https://code.claude.com/docs/en/plugins-reference

## License

[GPL-3.0](LICENSE)
