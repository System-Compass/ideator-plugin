# ideator-plugin

This repository holds the Ideator plugin for Claude Code and Codex. The plugin lets an AI tool report the cards in Ideator, the sticky-note cards app for Mac, by deadline. To install and use it, read [the plugin's README](plugins/ideator/README.md).

## Repository layout

| Path | What it is |
| --- | --- |
| `.claude-plugin/marketplace.json` | The Claude Code marketplace, which lists the plugin. |
| `.agents/plugins/marketplace.json` | The Codex marketplace, which lists the same plugin. |
| `plugins/ideator/.claude-plugin/plugin.json` and `plugins/ideator/.mcp.json` | The plugin manifest and connector settings that Claude Code reads. |
| `plugins/ideator/plugin.json` and `plugins/ideator/mcp.json` | The plugin manifest and connector settings that Codex reads, in the Agent Plugins format. |
| `plugins/ideator/scripts/ideator-mcp.sh` | The script that both tools run to start Ideator's connector. |
| `plugins/ideator/skills/report/SKILL.md` | The `report` skill. |
| `plugins/ideator/assets/icon.png` | Ideator's icon, which both tools show for the plugin. |

The two manifests repeat the plugin's name, version and description. When you change one, change the other to match. To check the Claude Code files, run `claude plugin validate .` and `claude plugin validate plugins/ideator`.

## License

The plugin is under the MIT license. See [LICENSE](LICENSE).
