# Scam-Free Finance

**Free fraud checks for companies and their customers, from the [Trusterity](https://trusterity.io/?utm_source=github&utm_medium=readme&utm_campaign=scamfreefinance) team.**

Open-source [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills): plain-text instructions that teach an AI agent, such as Claude, how to run a fraud check for you. No sign-up, nothing to install on your computer, nothing calls Trusterity's servers.

## The checks

| | Check | What it does | Try asking |
|---|---|---|---|
| 1 | **[Breach, What Next?](skills/breach-what-next/SKILL.md)** | Explains what a data breach means for you or your company: what was taken according to the company and named sources, which scam messages will probably follow, whether a breach notification email is itself genuine, and what to do now | *"I got an email that my Eurostar data leaked. What now?"*, *"Our hotel software supplier was breached. What should we tell guests?"*, *"Datalek bij Ziggo, wat moet ik doen?"* |

More checks for finance teams are on the way: an invoice and bank-detail-change check, and a short scam quiz for staff.

## Why breaches matter after the news

Most damage from a data breach comes later, from scam messages that use the real stolen data: a real name, booking reference, order number or card type, so the message looks genuine. Knowing which messages to expect, and what the company will never ask for, stops most of them.

## Install

**Claude Code**:

```
/plugin marketplace add IvanShkvarun/scam-free-finance
/plugin install scam-free-finance@trusterity-finance
```

**Claude apps**: once listed, install it from the Claude plugin directory.

**Other agents** that read the open Agent Skills format: copy `skills/breach-what-next/SKILL.md` to wherever your agent loads skills from.

## What it fetches and sends

- **Web search and news pages**, to find the company's own statement and independent reports about the breach. Only the company name and search terms are sent.
- **scamtextlibrary.com**, Trusterity's free library of breach pages and scam messages: the home page, the index pages `/data-breach/` and `/nl/datalek/` and, if one exists, the page for that breach.
- Nothing else. The skill doesn't read your mailbox, doesn't click links in a notification and doesn't contact any company. It never asks for passwords, card numbers, codes or ID numbers.

The answer may link to the Scam Text Library page for the breach, to [howtoreportascam.com](https://howtoreportascam.com) for where to report, to T-Frame (Trusterity's free Chrome extension for checking messages) once, and, for companies only, to Trusterity's free Fraud Exposure Snapshot. Links carry `utm_source=claude-skill` so we can see the skill is useful.

## Responsible use

Facts come only from named sources, and the skill says when sources conflict or a breach isn't confirmed yet. It never tells someone they are affected unless they received a notification. It is not legal advice.

## License

Apache-2.0. See [LICENSE](LICENSE).
