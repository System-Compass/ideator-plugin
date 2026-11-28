---
name: report
description: Report the user's Ideator cards by deadline. Read-only. Use only when the user asks what is on their plate or what is due, asks for a report of their cards, or types /ideator:report.
---

# Report Ideator cards by deadline

Read the user's cards from the `ideator` MCP server and list them by deadline.

## Get the cards

1. Call `list_cards` with `list: "current"`. Then call it with `list: "backlog"`.
2. Each reply starts with `Today is <weekday>, YYYY-MM-DD`, read from the user's Mac. Use that date as today, not your own idea of the date.
3. Each card has an ID, a title, an optional color, an optional deadline as `YYYY-MM-DD`, and its full Markdown. In the Markdown, `- [ ]` is an open checkbox and `- [x]` is a ticked one.

## If a call fails

- If the `ideator` server is missing or fails to start, say that the plugin needs Ideator in /Applications, and that Ideator's Settings › MCP › "Other ways to connect" covers other places. Stop.
- If the `ideator` server has no `list_cards` tool, tell the user to update Ideator. Stop.
- If the reply is the error `Reading is turned off in Ideator's Settings › MCP`, tell the user to turn on "Let AI tools read cards" in Ideator's Settings › MCP. Stop.
- For any other error, tell the user what went wrong in plain words.

## Label each dated card

Compare each deadline with today by calendar date, and give the card the first label that fits.

| Label | Deadline |
| --- | --- |
| Overdue | Before today. Add how late it is, such as "2 days late" or "1 day late". |
| Today | Today. |
| Tomorrow | The day after today. |
| This week | After tomorrow, up to and including the first Sunday after today. When today is Saturday, no card gets this label. When today is Sunday, the first Sunday after today is 7 days away. |
| Later | After that Sunday. |

Within a label, put the earliest deadline first. Keep cards with the same deadline in the order `list_cards` gave them. Leave out a label that has no cards.

## Write the report

1. Start with the date you used, such as "As of Wednesday, 2026-12-02."
2. Under the heading "Due on your desk", list the Current cards that have a deadline, under their labels. Under each card, list its open checkboxes, if it has any.
3. Under "Due in Backlog", list the Backlog cards that have a deadline in the same way.
4. Under "No deadline", list the titles of the Current cards without a deadline. Then say how many Backlog cards have no deadline, and offer to list them.

Show each card by its title and deadline. Leave out card IDs and colors. If a section has no cards, say so in one line.

## Rules

- Only read. Don't add or change cards, and don't suggest edits, unless the user asks.
- Leave Archive out unless the user asks about it.
- Don't send card text anywhere else, such as another tool, a file or a web service.

## Example

Suppose `list_cards` reports today as Wednesday, 2026-12-02 and returns these cards:

- Current: "Tax forms" due 2026-11-30, with `- [x] W-2` and `- [ ] 1099 from the bank`. "Call the plumber" due 2026-12-02. "Dentist" due 2026-12-03. "Gift for Sam" due 2026-12-05, with `- [ ] Pick a book` and `- [ ] Wrap it`. "Paint the hallway" due 2026-12-19. "Piano practice" and "Weekend in Maine" with no deadline.
- Backlog: "Renew passport" due 2027-01-15, and three cards with no deadline.

The first Sunday after Wednesday, 2026-12-02, is 2026-12-06. Write:

```markdown
As of Wednesday, 2026-12-02.

## Due on your desk

**Overdue**
- Tax forms, 2026-11-30, 2 days late
  - [ ] 1099 from the bank

**Today**
- Call the plumber, 2026-12-02

**Tomorrow**
- Dentist, 2026-12-03

**This week**
- Gift for Sam, 2026-12-05
  - [ ] Pick a book
  - [ ] Wrap it

**Later**
- Paint the hallway, 2026-12-19

## Due in Backlog

**Later**
- Renew passport, 2027-01-15

## No deadline

On your desk:
- Piano practice
- Weekend in Maine

Backlog has 3 cards with no deadline. Want me to list them?
```
