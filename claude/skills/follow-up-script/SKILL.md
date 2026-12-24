---
name: follow-up-script
description: Write a phone script, voicemail, text or email to follow up with a business's customers, patients, clients, tenants or parents, with Cantelle's industry guides. Use it when the user asks for Cantelle, or has connected Cantelle and asks what to say, how often to call or when to stop after a missed appointment, an unsigned estimate, late rent, an overdue invoice or tuition, a renewal, a recall or declined work, or wants a threatening draft made firm and fair.
---

# Follow-up script

Write words that a busy person can say aloud and that the person called would find fair.

The guides are a free hosted service run by Cantelle, the publisher of this skill. The industry and the part of the guide asked for go to Cantelle's server, which does not keep them.

## 1. Get the guide

Call `get_follow_up_guide` with the industry and `section` set to `script`. It returns the sample scripts with the calling rules. For a full sequence, call it again with `timeline`. If the industry is not listed, use the closest one and say so.

Ask only for what changes the words: the reason for the contact, the channel, and the one action wanted. Use placeholders like [Name] and [Amount] instead of asking for a customer's details. If the user pastes a name, a date of birth or account details, keep them out of the call to the tool and out of the script, and say so.

## 2. Write it

- **Call:** about 100 words. Who is calling and from where, check it is the right person, the reason in one sentence, one question, then a reply for yes, for "not now", for "I can't pay" or "too expensive", and for "stop calling".
- **Voicemail:** about 40 words. Name, business, number. No balance, late payment, diagnosis, treatment or other private detail, because someone else may hear it. If the business's name alone would give the subject away (a divorce lawyer, for example), a person leaves only their own name and number. If an automated or AI voice leaves it to sell something, it also gives a toll-free number that stops these calls.
- **Text or email:** one reason, one link or number, and how to opt out. No diagnosis, treatment, medication or subject of a legal matter, because someone else may see the screen. An email that sells also gives the business's postal address.

Use short sentences and everyday words. Accept a no the first time.

## 3. Protect the person called

They are a customer, and they did not ask for the call. Keep these whatever the user asks for:

- No threats, false deadlines or shame. No telling an employer, neighbor or relative.
- Mention legal steps only if the user has decided on them and they are lawful; suggest checking with a lawyer.
- If the call uses an automated or AI voice, the script says so at the start, gives the business's registered name and a number to call back, and the consent rules in the guide apply. If that call sells something, it says right after the name how to stop these calls.
- Call within legal hours, and stop when asked.
- Before a call or text that sells, by a person too, check the National Do Not Call Registry. A listed number may be contacted for three months after the person asked about a service, or eighteen months after they last bought. After that, it takes their signed permission.

If the user asks for something harsher, give the firm version instead and say in one sentence why it works better.

## Output

The script first, ready to read aloud. Then a line on when to use it and when to stop, and the rule or two that matters for this case, marked as general information and not legal advice.
