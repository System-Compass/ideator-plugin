# Ideator plugin

This plugin lets Claude report what is on your plate in Ideator, the sticky-note cards app for Mac. Ask what is due, and Claude lists the cards on your desk that have a deadline, soonest first, with their open checkboxes. Next come the Backlog cards that have a deadline, then the titles of the cards that have none. The report only reads your cards and never changes them.

The plugin is one skill, `report`. It holds no connector, script or program. The skill reads your cards through Ideator's own connection to Claude, which you turn on in the app.

## What you need

- The Ideator app for Mac. Ideator is a paid app for macOS 15 or later. Get it from [the Ideator website](https://system-compass.com).
- Claude Desktop or Claude Code on the same Mac, connected to Ideator as below.

## Connect Claude to Ideator

Install the plugin, then connect the Claude app you use.

### Claude Desktop

Ideator must be in your Applications folder.

1. In Ideator, open Settings › AI Tools.
2. Under "Connect an AI tool", click **Claude Desktop**. Claude Desktop opens Ideator's extension.
3. In Claude Desktop, click **Install**.
4. Start a new chat or session.

### Claude Code in Terminal

1. In Ideator, open Settings › AI Tools and click "Other ways to connect".
2. Click **Claude Code**. Ideator copies a command.
3. Paste the command into Terminal and press Return.
4. Start a new Claude Code session.

## What to ask

- "What's on my plate?" Claude reports your cards by deadline.
- "What's due this week?" Claude reads the same cards and answers from them.
- "Give me a report of my Ideator cards." Claude gives the same report. In Claude Code, you can also type `/ideator:report`.

## What the report shows

1. **Due on your desk** lists the cards in Current that have a deadline, under Overdue, Today, Tomorrow, This week and Later. Each card shows its open checkboxes.
2. **Due in Backlog** lists the cards in Backlog that have a deadline, under the same labels.
3. **No deadline** lists the titles of the Current cards without a deadline and says how many Backlog cards have none. Ask, and Claude lists those too.

The label "This week" runs through the coming Sunday. Archive stays out of the report unless you ask about it. Claude uses the date on your Mac, not its own idea of the date.

## What Claude reads and sends

When you ask for a report, Claude reads the text of your Current and Backlog cards, and of your Archive cards if you ask about them. That includes each card's title, deadline, color and checkboxes. Claude sends what it reads to Anthropic's servers, under Anthropic's terms. Ideator itself sends nothing.

The plugin stores nothing and contacts no server. Ideator's [Privacy Policy](https://system-compass.com/privacy/) says what the app itself sends.

Ideator's connection also lets Claude add a card when you ask for one. This plugin's skill doesn't use that. Claude can't edit, move or delete a card through Ideator.

To stop Claude from reading your cards, open Ideator's Settings › AI Tools and turn off "Let AI tools read cards". To stop it from adding cards, turn off "Let AI tools add cards" in the same place.

## If something goes wrong

- **Claude says Ideator isn't connected.** Follow "Connect Claude to Ideator" above, then start a new chat or session.
- **The Claude Desktop button is missing or dimmed.** If it is missing, choose Check for Updates in Ideator's menu. If it is dimmed, move Ideator to Applications and open it from there.
- **It says to press a button in Ideator.** Ideator's welcome window is waiting. Click its button, then ask again.
- **It says reading is turned off.** Turn on "Let AI tools read cards" in Ideator's Settings › AI Tools.
- **It says the running Ideator is older, or it has no `list_cards` tool.** Choose Check for Updates in Ideator's menu, then quit Ideator and open it again.

## Help and privacy

- Help with Ideator and its AI tools settings: [Ideator Support](https://system-compass.com/support/#ai-tools)
- Questions, and reports of a security problem in the plugin or the app: support@system-compass.com
- [Privacy Policy](https://system-compass.com/privacy/) and [Terms of Use](https://system-compass.com/terms/)

## License

This plugin is under the MIT license. See [LICENSE](LICENSE). Ideator and its icon are trademarks of System Labs LLC.
