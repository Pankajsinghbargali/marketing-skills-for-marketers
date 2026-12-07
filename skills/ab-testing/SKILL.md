# A/B Testing

## Purpose in this collection

- This skill is part of Marketing Skills for Marketers and decides how the user tests changes to ads, pages, flows and prices without fooling himself.

- Read the product-marketing custom skill plus the saved context in ~/MEMORY.md and the relevant files under ~/workspace before you ask the user anything.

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

- Verify every link live with `browser.open` before you put it in front of the user.

Inspired by the topic list of Corey Haines marketingskills.
