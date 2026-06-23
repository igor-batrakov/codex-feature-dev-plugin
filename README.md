# Codex Feature Dev Plugin

Codex adaptation of Anthropic's `feature-dev` workflow from
`anthropics/claude-plugins-official`.

The plugin adds a `$feature-dev` skill for structured feature development:

1. discovery;
2. codebase exploration;
3. clarifying questions;
4. architecture design;
5. implementation;
6. quality review;
7. summary.

## Install

Add this repository as a Codex plugin marketplace:

```bash
codex plugin marketplace add https://github.com/igor-batrakov/codex-feature-dev-plugin.git
```

Install and enable the plugin:

```bash
codex plugin add feature-dev@boost-tools
```

Restart Codex or open a new chat after installation.

## Use

Invoke the skill explicitly:

```text
Use $feature-dev to add user authentication to this project
```

You can also select `feature-dev` from `/skills`.

## Optional Custom Agents

The plugin works without extra setup. For better parallel exploration,
architecture, and review roles, clone the repository and copy the optional
agents:

```bash
git clone https://github.com/igor-batrakov/codex-feature-dev-plugin.git /tmp/codex-feature-dev-plugin
mkdir -p ~/.codex/agents
cp /tmp/codex-feature-dev-plugin/optional-agents/*.toml ~/.codex/agents/
```

Restart Codex after copying agent files.

## License

Apache-2.0. This local Codex adaptation is derived from Anthropic's
Apache-2.0 `feature-dev` plugin.
