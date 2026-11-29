# Ideator plugin

This plugin lets an AI tool report what is on your plate in Ideator, the sticky-note cards app for Mac. Ask what is due, and the AI tool lists the cards on your desk that have a deadline, soonest first, with their open checkboxes. Next come the Backlog cards that have a deadline, then the titles of the cards that have none. The report only reads your cards and never changes them.

The plugin works in Claude Code, in Claude Desktop's Cowork and Code tabs, and in Codex. It adds two things: Ideator's connector, which is an MCP server named `ideator`, and one skill, `report`.

## What you need

- The Ideator app for Mac, installed in `/Applications`. Get it from [the Ideator website](https://system-compass.com).
- Claude Code, Claude Desktop or Codex.

The plugin starts the connector from `/Applications/Ideator.app`. If Ideator is somewhere else, the connector doesn't start. In that case, open Ideator's Settings › AI Tools › "Other ways to connect" and follow the steps there instead of installing this plugin.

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

## Get a report

Ask "What's on my plate?" or "What's due?" In Claude Code, you can also type `/ideator:report`.

The report has three parts:

1. **Due on your desk** lists the cards in Current that have a deadline, under Overdue, Today, Tomorrow, This week and Later. Each card shows its open checkboxes.
2. **Due in Backlog** lists the cards in Backlog that have a deadline, under the same labels.
3. **No deadline** lists the titles of the Current cards without a deadline and says how many Backlog cards have none. Ask, and the AI tool lists those too.

The label "This week" runs through the coming Sunday. Archive stays out of the report unless you ask about it. The AI tool uses the date on your Mac, not its own idea of the date.

## What the AI tool reads and sends

When you ask for a report, the AI tool reads the text of your Current and Backlog cards, and of your Archive cards if you ask about them. That includes each card's title, deadline, color and checkboxes. The AI tool sends what it reads to its own servers, under its own terms. Ideator itself sends nothing.

The connector also lets an AI tool add a card. Ideator tells AI tools to add one only when you ask. The report never adds or changes cards.

## Turn reading off

To stop AI tools from reading your cards, open Ideator's Settings › AI Tools and turn off "Let AI tools read cards". The report then tells you that reading is off, and reads nothing.

## What the plugin runs

The plugin runs one script, `scripts/ideator-mcp.sh`. The script starts `ideator-mcp`, a helper that ships inside `Ideator.app`. This repository holds no app code.

## License

This plugin is under the MIT license. See [LICENSE](LICENSE). Ideator and its icon are trademarks of System Labs LLC.
