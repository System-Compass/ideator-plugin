# ideator-plugin

This repository holds the Ideator plugin for Claude Code, Claude Desktop and Codex. The plugin lets an AI tool report the cards in [Ideator](https://system-compass.com), the sticky-note cards app for Mac, by deadline, and add a card when you ask. For what the report shows and what the AI tool reads, see [the plugin's README](plugins/ideator/README.md).

## Install

You need the Ideator app for Mac in `/Applications`. Then follow the steps for the AI tool you use.

### Claude Code in Terminal

Run this in Terminal. It needs Claude Code 2.1.292 or later.

```bash
claude plugin install ideator --marketplace System-Compass/ideator-plugin
```

If Terminal answers `command not found: claude`, your Mac doesn't have Claude Code's terminal command. Follow the Claude Desktop steps below, or [install Claude Code](https://code.claude.com/docs/en/setup) and run the command in a new Terminal window.

### Claude Desktop, in the Cowork or Code tab

1. Open **Customize**, then **Plugins**. In Cowork, open the Cowork tab first.
2. Click **Add**, then **Add marketplace**, then **Add from a repository**.
3. Enter `System-Compass/ideator-plugin`.
4. Install **Ideator** from the list.

If the card tools don't appear in a new session, follow the Chat tab steps instead.

### Claude Desktop, in the Chat tab

The Chat tab doesn't run a plugin's connector, so connect Ideator directly:

1. In Ideator, open Settings › AI Tools and click "Other ways to connect".
2. Click **Claude Desktop**. Ideator copies the setup.
3. In Claude Desktop, open Settings › Developer › Edit Config and paste the setup into the file. If the file already has `"mcpServers"`, add only the `"ideator"` entry to it.
4. Quit and reopen Claude Desktop.

Claude can then add cards and read them. These steps don't install the `report` skill, but asking "What's due?" still works.

### Codex

Add the marketplace, then add the plugin:

```bash
codex plugin marketplace add System-Compass/ideator-plugin
codex plugin add ideator@ideator-plugin
```

After any of these, start a new session so that the tool loads Ideator.

## Repository layout

| Path | What it is |
| --- | --- |
| `.claude-plugin/marketplace.json` | The Claude Code marketplace, which lists the plugin. |
| `.agents/plugins/marketplace.json` | The Codex marketplace, which lists the same plugin. |
| `plugins/ideator/.claude-plugin/plugin.json` and `plugins/ideator/.mcp.json` | The plugin manifest and connector settings that Claude Code reads. |
| `plugins/ideator/plugin.json` and `plugins/ideator/mcp.json` | The plugin manifest and connector settings that Codex reads, in the Agent Plugins format. |
| `plugins/ideator/scripts/ideator-mcp.sh` | The script that both tools run to start Ideator's connector. |
| `plugins/ideator/skills/report/SKILL.md` | The `report` skill. |
| `plugins/ideator/assets/` | Ideator's icon, which both tools and their plugin directories show for the plugin. |

The two manifests repeat the plugin's name, version, description and links. When you change one, change the other to match, and raise the version in both with every release. The Install section above is repeated in the plugin's README, so change both together. To check the Claude Code files, run `claude plugin validate .` and `claude plugin validate plugins/ideator --profile directory --strict`.

## License

The plugin is under the MIT license. See [LICENSE](LICENSE).
