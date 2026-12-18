# Secruna plugins for Claude Code

This repository is a Claude Code plugin marketplace. It holds one plugin, `secruna`.

## The `secruna` plugin

The plugin adds one command, `/secruna:scan`. It runs the local Secruna CLI on the current project:

```text
secruna scan --output json --deterministic --fail-on none --quiet .
```

It then shows the findings grouped by severity. The plugin allows only this exact command. It has no hooks,
MCP servers, agents or skills, and it does not edit files unless you ask.

The plugin does not install the CLI. Install it first with one of:

- Homebrew: `brew install --cask secruna/tap/secruna`
- npm: `npm install -g @secruna/cli`
- a release archive from https://github.com/secruna/secruna/releases, with its checksum verified

## Install

In Claude Code:

```text
/plugin marketplace add Secruna/claude-plugins
/plugin install secruna@secruna
```

Then run `/secruna:scan` in your project.

## Version

The plugin version matches the Secruna CLI release it was published with. The plugin source lives in
[`integrations/claude-plugin`](https://github.com/secruna/secruna/tree/main/integrations/claude-plugin) of the
`secruna/secruna` repository.

## License

Apache-2.0. See [LICENSE](LICENSE).
