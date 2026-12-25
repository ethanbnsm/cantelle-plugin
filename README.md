![Cantelle: what missed follow-ups cost, worked out in your assistant](assets/banner.png)

# Cantelle for AI assistants

Work out what missed follow-ups cost your business, and what to say to the people you follow up with.

- **23 calculators**, each for one industry: no-shows, unsold estimates, late payments, lapsed renewals, missed visits, open spots.
- **One follow-up guide per industry**: when to contact people, call scripts, the calling rules and, in most of them, the numbers to track.
- **Calling hours by state**: whether a sales call is allowed there right now, until when, and under which law.
- **Two skills** that put them to use: a cost review and a script writer.

Free, read-only, no account. For owners and managers of US service businesses, and for the people who advise them.

*Hotels, restaurants, property managers, law firms, private schools, child care, insurance agencies, dental, optometry, physical therapy, pharmacies, veterinary clinics, auto repair, HVAC, plumbing, electrical, roofing, landscaping, moving, cleaning, pool service, appliance repair, and firms looking for companies to buy.*

Claude, for example, shows the answer as a card like this one:

![HVAC replacement estimates that don't close come to about $2,574,000 a year, with the monthly figure, the gross profit and a what-if](assets/hvac.png)

## Add it

Any app that accepts a remote MCP server needs only this address (Streamable HTTP, no key, no sign-in):

```
https://cantelle.app/mcp
```

**Claude**: [open Cantelle in Claude's directory](https://claude.ai/directory/connectors/cantelle) and connect it.

**Claude Code**, with the two skills:

```bash
claude plugin marketplace add ethanbnsm/cantelle-plugin
claude plugin install cantelle@cantelle
```

or the calculators and guides alone:

```bash
claude mcp add --transport http cantelle https://cantelle.app/mcp
```

**Cursor**, and other apps with an `mcpServers` settings file:

```json
{
  "mcpServers": {
    "cantelle": { "url": "https://cantelle.app/mcp" }
  }
}
```

**Gemini CLI**:

```bash
gemini extensions install https://github.com/ethanbnsm/cantelle-plugin
```

**Antigravity CLI**, which replaced Gemini CLI on Google's free, Pro and Ultra plans:

```bash
agy plugin install https://github.com/ethanbnsm/cantelle-plugin
```

**Kiro**: in the Powers panel, choose *Add Custom Power*, then *Import power from a repository URL*, and paste `https://github.com/ethanbnsm/cantelle-plugin`.

**Hermes Agent**:

```bash
hermes plugins install ethanbnsm/cantelle-plugin --enable
```

Hermes 1.0 and later ask before they use a tool, until you choose *Session* or *Always* for that tool. Hermes 0.23.6 and earlier run read-only tools without asking.

## Questions to try

- I run an HVAC company. We present 30 replacement estimates a month, close 35%, and the average system is $11,000 at a 40% margin. What are the unsold ones worth?
- My 40-room hotel sells 80% of its rooms at $220 a night, and 5% of bookings never show up. What does that cost me a year?
- Write me a follow-up plan and a short call script for dental patients who left with treatment unscheduled.

An answer gives the main figure, how it breaks down, a what-if, and a link to the same calculator with its formula. If you leave a number out, the answer names it and says what it used instead. It is an estimate from your own totals, not a forecast, and not financial or legal advice.

## Your data

- **No program to install.** This repository holds settings, pictures and short text instructions. The calculators run on our server. Some apps show a card with the answer: when you change a number on it, the card works out the new figure on your device and sends us nothing.
- **What is sent.** When your assistant uses a tool, it sends that tool's inputs to `cantelle.app`: the totals you gave, the industry and the part of the guide you asked for, or the US state and the time of a call. We work out the answer, send it back and keep none of it. Some apps add technical details. ChatGPT, for example, can send an anonymous ID and an approximate location. We do not use, keep or log them.
- **What is logged.** The name of the tool used, never what you asked. Our host, Vercel, keeps its usual technical log of the request, with the IP address; the part we can read is deleted within 30 days.
- **Links.** Links to cantelle.app in the answers carry `utm_source=ai-assistant`, so that we can count the visits that come from assistants. A calculator link holds your numbers after the `#`, the part of an address that browsers do not send.
- **Business totals only.** Never send a customer's, patient's or tenant's details, or a phone number.
- **Read-only.** The tools change nothing. They live on our server, so they can change without a new version of this repository.

## Terms of use

The plugin, the calculators, the guides and the calling hours are free. You may use their answers, plans and scripts in your own business. By using them you accept these terms.

- **An estimate, not a promise.** A figure is worked out from the numbers you give and says nothing about what you will recover. The guides are general information. Nothing here is financial, legal or medical advice.
- **Your calls are yours.** The calling hours are our reading of each law on the date shown. Rules on calls, texts, fees and privacy change and differ by state. Check the ones that apply to you before you contact people. You are responsible for what you send and say.
- **Totals only.** Do not send details that identify a customer, patient, client or tenant.
- **As it is.** Everything is provided as it is and as available, without warranty of any kind, and can change or stop at any time. To the extent the law allows, neither Cantelle nor the people behind it are liable for a loss that comes from using it, and never for more than $100 in total.

The [terms](https://cantelle.app/terms) and the [privacy policy](https://cantelle.app/privacy) of cantelle.app apply as well. Questions: support@cantelle.app.

## In this repository

- At the root: the skills, the pictures and the settings for Cursor, Gemini CLI, Antigravity, Kiro and Hermes.
- In `claude/`: the same plugin, packaged for Claude.

## Help

[Setup and common problems](https://cantelle.app/ai-assistants?utm_source=github&utm_medium=directory), or write to support@cantelle.app. To report a security problem: [cantelle.app/security](https://cantelle.app/security).

## Who makes it

[Cantelle](https://cantelle.app/?utm_source=github&utm_medium=directory) is an AI voice agent that calls a business's existing customers, in its name, about open estimates, renewals, appointments and balances. For investment firms, it calls the owners of companies they would like to buy. It says it is an AI. The calculators and guides are free and work without it.

## License

[MIT](LICENSE) for the settings and skills in this repository. It does not cover the Cantelle name and logo, the pictures in `assets/`, or the guides and calculators served at cantelle.app.

The other product names on this page belong to their owners, who do not sponsor or endorse this plugin.
