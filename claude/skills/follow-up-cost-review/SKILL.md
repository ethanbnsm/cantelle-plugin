---
name: follow-up-cost-review
description: Work out what missed follow-ups cost a business and what to fix first, with Cantelle's calculators. Use it when the user asks for Cantelle, or has connected Cantelle and asks what no-shows, unsold estimates, late payments, lapsed renewals, cancellations or empty spots cost their own business, whether calling customers back is worth it, which number to improve first, or for a follow-up plan with figures.
---

# Follow-up cost review

Turn a business's own totals into one clear figure, the number that moves it most, and a short plan.

The calculators are a free hosted service run by Cantelle, the publisher of this skill. The totals in each call go to Cantelle's server, which works out the answer and does not keep them.

## 1. Pick the calculator

Match the business to one `estimate_*` tool of the Cantelle connector. If two fit (a landscaper who also cleans pools), ask which one first. If none fits, say so and do the arithmetic yourself, without presenting it as a Cantelle figure.

## 2. Ask once

Ask for every missing number in a single message, with the report it usually comes from. People answer one list; they abandon a questionnaire.

- Accept rough numbers and say you did.
- Convert each number to the period its input asks for (a week, a month or a year), and "a third" to 33%.
- Percentages are plain numbers: 40 means 40%.
- If the user does not know a number, leave it out. The notes say what the tool used instead, and `example_inputs` lists every number the user did not give.
- If the business does not do a kind of work the tool asks about, send 0 for it.

Send totals only. If the user pastes names, dates of birth or account details, leave them out and say so: the calculation does not need them, and the people concerned did not agree to it.

## 3. Read the result honestly

- Lead with the figure and its period, exactly as the tool words them. Most figures cover a year; some cover a month or a season, and unsigned electrical estimates or roofing claims are a total for today. Never turn one into another: past-due rent for a month, times twelve, is not a year's loss.
- Name each example input. If an example drives the headline, say that the figure is not theirs yet and ask for the real number. If the notes say a part was not counted, say so and ask if it applies.
- It is an estimate of what is at stake, not money that will come back. Never promise a recovery.

## 4. Find what matters most

Run the tool again with one realistic change at a time (for example no-shows 5% to 4%, renewals 75% to 80%), up to three runs. Compare the results in a small table: change, new figure, difference. Recommend the one with the best gain for the least work.

## 5. Offer the plan

Offer a follow-up plan. If the user wants it, call `get_follow_up_guide` for the same industry and give: who to contact, on which day, what to say, when to stop, and which numbers to track if the guide names some. Keep the calling rules that apply.

## Output

**[Figure and its period]** in one sentence, then: numbers used (theirs / examples), the what-if table, the first thing to change, the next step. Keep it under a page.
