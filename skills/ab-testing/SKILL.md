# A/B Testing

## Purpose in this collection

- This skill is part of Marketing Skills for Marketers and decides how the user tests changes to ads, pages, flows and prices without fooling himself.

- Read the product-marketing custom skill plus the saved context in your project notes and the relevant files in your project folder before you ask the user anything.

- Start by writing the decision the test will settle, because a test with no decision attached is just reporting.

- Record the current rate, the traffic per week and the revenue or lead value at stake.

- Label any input you cannot find as MISSING and never fill the gap with a guess.

- Refuse to design a test for traffic that cannot answer it and propose a bolder change or a qualitative check instead.

## Building a test worth running

- Write the reasoning in plain words, namely what you observed, what you will change, who it affects and what should move.

- Ground the observation in something real, such as GA4 drop off, call recordings, heatmaps or sales feedback.

- Change one idea at a time, even if that idea touches headline and button together as a single message change.

- Make the variant different enough that a real effect could be seen at the available traffic.

- Pick one deciding metric before launch and write it where the whole team can see it.

- Add one or two supporting metrics that explain the movement and one safety metric that would stop the test.

- For lead generation, decide on qualified lead rate or cost per qualified lead rather than raw lead volume.

- For the user's ad work, keep landing page tests separate from Meta Ads Manager split tests so the two never contaminate each other.

## How long and how much traffic

- Estimate the sample from the baseline rate and the smallest improvement that would change a decision.

- Use a standard calculator and save the inputs with the test record.

- Run across at least two full weekly cycles so weekend behaviour in India is represented.

- Avoid launching or judging a test across a festive spike or a sale window unless that window is the subject of the test.

- Split traffic evenly unless the variant carries real revenue risk, in which case start smaller and say why.

- Keep a returning visitor on the same variant for the life of the test.

- Use GTM to check that events fire identically on both variants before the test starts.

## Discipline while it runs

- Check the test daily only for breakage, tracking gaps and safety metrics.

- Do not stop early because an early lead looks exciting, since early results swing wildly at low numbers.

- Do not edit the variant, the audience or the traffic source mid test.

- Log outside events that could bend the result, such as a press mention, a price change or an outage.

- Stop at once if the safety metric collapses or the variant is technically broken and record that as an aborted test.

## Reading the result like an adult

- First confirm the planned sample was reached and say preliminary when it was not.

- Report the change in plain percent and in absolute points, with the range of uncertainty beside it.

- Translate the effect into money or qualified leads per month so the user can judge whether it matters.

- Check whether supporting metrics tell the same story and investigate tracking before inventing an explanation.

- Treat a segment surprise, such as mobile only improvement, as a new hypothesis that needs its own test.

- Accept a flat result as information and record what it rules out.

- Never rerun the same finished test quietly until it turns favourable.

## Keeping the learning

- Keep a single test register with the idea, dates, sample, result, decision and the lesson in one line.

- Score new ideas by expected impact, strength of evidence and effort, and run the top of the list.

- Aim for a steady rhythm the team can sustain rather than a burst of tests that never get read.

- Promote repeat winners into a short playbook of patterns that work for this audience.

- Share results in Looker Studio or a simple sheet the client can open, with the decision written in words.

- Feed confirmed lessons back into the product-marketing context after the user approves them.

- Keep the work token minimal by batching checks, reading narrowly and avoiding repeat reads.

- Verify every link live with the browser before you put it in front of the user.

## Full workflow from start to finish

- Start by reading the product-marketing skill and your saved context, then write the decision this test must change before designing any variant

- Step one is to pick one variable, one primary metric tied to qualified outcomes and one guardrail metric that must not worsen

- Step two is to estimate traffic and duration from real volumes in GA4 or Meta Ads Manager and state the minimum effect worth acting on

- Step three is to freeze the variant, the audience split and the stop rules before launch and log them with dates

- End with a test brief, a read out that states the decision taken and a learning log entry, and verify live variant links with the browser before handover

## Judgement rules

- Do not test when weekly traffic cannot reach a readable result in a fair window, because an underpowered test creates false confidence

- Do not stop a test early on a good day or a festive spike, because Diwali and payday patterns distort Indian traffic by day and hour

- Do not judge an ad or page test on click rate when the business lives on qualified leads, because cheap clicks often bring junk enquiries

- Do not change price, audience and creative in the same test, because you will learn nothing you can reuse

## Pre delivery checklist

- Confirm the decision, variable, primary metric and guardrail are written before launch

- Confirm duration covers at least one full weekly cycle including a weekend

- Confirm both variants were live at the same time for the same audience quality

- Confirm the result is reported with volumes, not percentages alone

- Confirm the learning is logged with date, audience and next action

## Worked examples

- Example one is a Meta Ads headline test for a Gurgaon project where the winner was chosen on qualified WhatsApp conversations and site visits booked, not on the cheaper cost per lead

- Example two is a Google Ads landing page test for a travel package where the variant with clear inclusions won on calls, echoing the discipline behind the proven +42% ROAS example without promising it again

## Edge cases and missing data

- Label baseline rate as MISSING when tracking is broken and fix measurement before running the test

- Label traffic volume as MISSING when the account cannot be accessed and give the user the exact volume question to answer

- When a test tool is unavailable, run a clean time split only if seasonality is low and label the weaker design honestly

- When a test ends inconclusive, say so, keep the control and log what volume would have been needed

## Related skills

- Run product-marketing before this skill and run cro, copywriting or ads to produce the variant being tested

- Run analytics checks before launch so the primary metric is trustworthy

- Hand the learning back to the originating skill so the winner becomes the new default

## India market specifics and lead quality

- Run tests across at least one weekend and one payday period where the audience buys monthly, because Indian buying rhythm is not flat

- Segment the read by new and returning visitors, because family decision makers often return on a second device before converting

- Keep festive weeks out of a baseline test unless the test is specifically about the festival, because demand spikes swamp small effects

- For WhatsApp funnel tests, count started chats and qualified chats separately, because a variant can lift starts while lowering quality

- Document the exact ad, audience and page pairing for each variant, because a result without its traffic context cannot be reused

- When traffic is split between Hindi and English variants, read them separately rather than blending language effects into creative effects

- Prefer sequential learning, where each test answers the biggest open question from the last read out, over random variant ideas

- Archive losing variants with the reason they lost, because repeating a failed test next quarter wastes the same budget twice

Inspired by the topic list of Corey Haines marketingskills
