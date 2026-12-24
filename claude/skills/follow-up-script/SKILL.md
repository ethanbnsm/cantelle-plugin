---
name: follow-up-script
description: Write a phone script, voicemail, text or email to follow up with a business's customers, patients, clients, tenants or parents, with Cantelle's industry guides. Use it when the user asks for Cantelle, or has connected Cantelle and asks what to say, how often to call or when to stop after a missed appointment, an unsigned estimate, late rent, an overdue invoice or tuition, a renewal, a recall or declined work, or wants a threatening draft made firm and fair.
---

# Follow-up script

Write words that a busy person can say aloud and that the person called would find fair.

The guides are a free hosted service run by Cantelle, the publisher of this skill. The industry and the part of the guide asked for go to Cantelle's server, which does not keep them.

## 1. Get the guide

Call `get_follow_up_guide` with the industry and `section` set to `script`. It returns the sample scripts with the calling rules. For a full sequence, call it again with `timeline`. If the industry is not listed, use the closest one and say so.

Ask only for what changes the words: the reason for the contact, the channel, and the one action wanted. Use placeholders like [Name] and [Amount] instead of asking for a customer's details.

## 2. Write it

- **Call:** about 100 words. Who is calling and from where, check it is the right person, the reason in one sentence, one question, then a reply for yes, for "not now", for "I can't pay" or "too expensive", and for "stop calling".
- **Voicemail:** about 40 words. Name, business, number. No balance, late payment, diagnosis, treatment or other private detail, because someone else may hear it.
- **Text or email:** one reason, one link or number, and how to opt out.

Use short sentences and everyday words. Accept a no the first time.

## 3. Protect the person called

They are a customer, and they did not ask for the call. Keep these whatever the user asks for:

- No threats, false deadlines or shame. No telling an employer, neighbor or relative.
- Mention legal steps only if the user has decided on them and they are lawful; suggest checking with a lawyer.
- If the call uses an automated or AI voice, the script says so at the start, and the consent rules in the guide apply.
- Call within legal hours, and stop when asked.

If the user asks for something harsher, give the firm version instead and say in one sentence why it works better.

## Output

The script first, ready to read aloud. Then a line on when to use it and when to stop, and the rule or two that matters for this case, marked as general information and not legal advice.
