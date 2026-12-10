# Ideator plugin

This plugin lets an AI tool report what is on your plate in Ideator, the sticky-note cards app for Mac. Ask what is due, and the AI tool lists the cards on your desk that have a deadline, soonest first, with their open checkboxes. Next come the Backlog cards that have a deadline, then the titles of the cards that have none. The report only reads your cards and never changes them.

The plugin works in Claude Code, in Claude Desktop's Cowork and Code tabs, and in Codex. It adds two things: Ideator's connector, which is an MCP server named `ideator`, and one skill, `report`. The connector has two tools. The report reads your cards with `list_cards`, and `add_card` adds a card when you ask for one.

## What you need

- The Ideator app for Mac, installed in `/Applications`. Ideator is a paid app for macOS 15 or later. Get it from [the Ideator website](https://system-compass.com).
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

The Chat tab doesn't run a plugin's connector, so install Ideator's extension instead:

1. In Ideator, open Settings › AI Tools.
2. Under "Connect an AI tool", click **Claude Desktop**. Claude Desktop opens Ideator's extension.
3. In Claude Desktop, click **Install**.
4. Start a new chat.

Claude can then add cards and read them. The extension doesn't include the `report` skill, but asking "What's due?" still works.

If "Connect an AI tool" has no Claude Desktop button, choose Check for Updates in Ideator's menu. If the button is dimmed, move Ideator to Applications and open it from there. To set Claude Desktop up by hand instead, click "Other ways to connect", then **Claude Desktop**. The line under the buttons says where to paste what Ideator copies.

### Codex

Add the marketplace, then add the plugin:

```bash
codex plugin marketplace add System-Compass/ideator-plugin
codex plugin add ideator@ideator-plugin
```

After any of these, start a new session so that the tool loads Ideator.

## What to ask

- "What's on my plate?" The AI tool reports your cards by deadline.
- "What's due this week?" The AI tool reads the same cards and answers from them.
- "Put this in Ideator: call the plumber, due Friday." The AI tool adds a card with that title and deadline.

## Get a report

Ask "What's on my plate?" or "What's due?" In Claude Code, you can also type `/ideator:report`.

The report has three parts:

1. **Due on your desk** lists the cards in Current that have a deadline, under Overdue, Today, Tomorrow, This week and Later. Each card shows its open checkboxes.
2. **Due in Backlog** lists the cards in Backlog that have a deadline, under the same labels.
3. **No deadline** lists the titles of the Current cards without a deadline and says how many Backlog cards have none. Ask, and the AI tool lists those too.

The label "This week" runs through the coming Sunday. Archive stays out of the report unless you ask about it. The AI tool uses the date on your Mac, not its own idea of the date.

## Add a card

Ask the AI tool to put something in Ideator. It adds one card to your stack, with the title you gave and, if you gave them, text, a color and a deadline. Ideator tells AI tools to add a card only when you ask. An AI tool can't edit, move or delete a card through Ideator.

## What the AI tool reads and sends

When you ask for a report, the AI tool reads the text of your Current and Backlog cards, and of your Archive cards if you ask about them. That includes each card's title, deadline, color and checkboxes. The AI tool sends what it reads to its own servers, under its own terms. Ideator itself sends nothing.

When you ask for a card, the AI tool gives Ideator the card's title and text, and Ideator saves the card as a file on your Mac. The report never adds or changes cards.

The plugin stores nothing and contacts no server. The connector reaches Ideator on your Mac only. Ideator's [Privacy Policy](https://system-compass.com/privacy/) says what the app itself sends.

## Turn reading or adding off

To stop AI tools from reading your cards, open Ideator's Settings › AI Tools and turn off "Let AI tools read cards". The report then tells you that reading is off, and reads nothing. To stop AI tools from adding cards, turn off "Let AI tools add cards" in the same place.

## What the plugin runs

The plugin runs one script, `scripts/ideator-mcp.sh`. The script starts `ideator-mcp`, a helper that ships inside `Ideator.app`. This repository holds no app code.

## If something goes wrong

- **The AI tool says the `ideator` connector is missing or didn't start.** Ideator isn't in `/Applications`. Move it there and start a new session, or follow Ideator's Settings › AI Tools › "Other ways to connect".
- **It says to press a button in Ideator.** Ideator's welcome window is waiting. Click its button, then ask again.
- **It says reading or adding is turned off.** Turn on "Let AI tools read cards" or "Let AI tools add cards" in Ideator's Settings › AI Tools.
- **It says Ideator is read-only.** A read-only Ideator can't add cards. Ideator's Settings › Purchase says why. The report still works.
- **It says the running Ideator is older, or it has no `list_cards` tool.** Choose Check for Updates in Ideator's menu, then quit Ideator and open it again.

## Help and privacy

- Help with Ideator and its AI tools settings: [Ideator Support](https://system-compass.com/support/#ai-tools)
- Questions, and reports of a security problem in the plugin or the app: support@system-compass.com
- [Privacy Policy](https://system-compass.com/privacy/) and [Terms of Use](https://system-compass.com/terms/)

## License

This plugin is under the MIT license. See [LICENSE](LICENSE). Ideator and its icon are trademarks of System Labs LLC.
