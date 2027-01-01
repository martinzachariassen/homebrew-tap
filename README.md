# martinzachariassen/homebrew-tap

[![tests](https://github.com/martinzachariassen/homebrew-tap/actions/workflows/tests.yml/badge.svg)](https://github.com/martinzachariassen/homebrew-tap/actions/workflows/tests.yml)

[Homebrew](https://brew.sh) formulae for my projects. Works on macOS and Linux.

```sh
brew install martinzachariassen/tap/domeneshop-mcp
```

Use the full name the first time: it adds this tap and tells Homebrew to trust that
one formula, which [Homebrew requires](https://docs.brew.sh/Tap-Trust) for taps that
are not its own. After that, the short name works, as in `brew upgrade domeneshop-mcp`.

## Formulae

| Formula | Description |
| --- | --- |
| [`domeneshop-mcp`](https://github.com/martinzachariassen/domeneshop-mcp) | MCP server for the Domeneshop API: domains, DNS, HTTP forwards, dynamic DNS and invoices |

### domeneshop-mcp

An [MCP](https://modelcontextprotocol.io) server that lets AI assistants (Claude
Code, Claude Desktop, Cursor, VS Code, Codex and others) manage your
[Domeneshop](https://www.domeneshop.no) account. Homebrew installs Node.js as a
dependency, so nothing else is needed. Check the install with:

```sh
domeneshop-mcp --version
```

Then register it with your client, using `domeneshop-mcp` as the command. GUI
apps such as Claude Desktop usually don't see Homebrew's `PATH`, so give them the
full path, printed by `echo "$(brew --prefix)/bin/domeneshop-mcp"`.

API credentials, client setup and the full tool list are in the
[domeneshop-mcp README](https://github.com/martinzachariassen/domeneshop-mcp#readme).

## Updating and uninstalling

```sh
brew update && brew upgrade domeneshop-mcp   # newest release
brew uninstall domeneshop-mcp
brew untap martinzachariassen/tap            # remove the tap itself
```

## How releases reach this tap

Version bumps are automated. When a project publishes a release to npm, a GitHub
App opens a pull request here with the new `url` and `sha256`. `brew test-bot`
installs, audits and tests the formula on macOS and Ubuntu, and the pull request
merges once both pass. The new version is then available through `brew upgrade`.

## Troubleshooting

- **`command not found` in a GUI app**: use the full path shown above.
- **Something looks broken after an upgrade**: run `brew doctor`, then
  `brew reinstall domeneshop-mcp`.
- **Bugs and feature requests**: open an issue in the project's repository,
  e.g. [domeneshop-mcp issues](https://github.com/martinzachariassen/domeneshop-mcp/issues).
  Problems with installing or upgrading a formula
  [go here](https://github.com/martinzachariassen/homebrew-tap/issues/new/choose).

## License

[MIT](LICENSE)
