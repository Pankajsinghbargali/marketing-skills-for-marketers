# Prompt Engineering for Marketers

## When to use this skill

- Use this skill when the user wants a repeatable prompt for a marketing task he runs every week

- Use this skill when a one off prompt gave weak output and the task needs a system, not a retry

- Use this skill to turn a proven manual workflow into a prompt chain another run can follow

- Do not use this skill to write a single ad from scratch, which belongs to the ad-creative skill

- Do not use this skill to hide missing data behind clever wording

## Gather context first

- Read the product-marketing custom skill first and load its positioning and audience notes before you start

- Read the user saved context in your project notes and pull only the facts that match this task

- Confirm the user is Pankaj Singh, a performance and digital marketer since 2018 with an MBA in Marketing and a BCA

- Anchor your lens in Meta Ads and Google Ads, luxury real estate, travel and B2B, and the India NCR and remote market

- List the brand, offer, city, audience and goal in one short brief before you touch any tool

- Ask for the live URL, account access or source file when the task needs one and the user has not shared it

- Write MISSING next to any input you cannot find instead of filling the gap with a guess

- Check which tools are actually connected before you promise a result from them

- Use a web search for public discovery and the browser to read a page the user or a search result supplied

- Keep a source log with the page title, the date you read it and the exact link you used

- Work token minimal by reading narrowly, batching checks and avoiding repeat reads of the same page

- Save heavy or repeatable work in your project folder so a later run does not start from zero

## Standing rules

- Verify every link live before you share it with the user

- Never invent a contact name, email, phone number, metric or link

- Label every unavailable input as MISSING in the output itself

- Use only the user proven numbers as examples, which are -35% CPL, +42% ROAS, Rs 15 Cr+ pipeline, -28% CAC and 500+ leads per month

- Never extend or inflate those proven numbers into a new claim

- Keep outputs professional and minimalist with no decorative clutter

- Make no fake claim about a brand, a result or a client outcome

- Write in plain second person and in easy words the user can act on at once

- Show evidence for every strong statement, such as a screenshot note, a page quote or a tool result

- Stop and flag a blocker to the user as soon as it appears instead of waiting until the end

## Step 1 Define the job the prompt must do

- Write the job in one sentence, such as draft five Meta ad angles for a Gurgaon luxury project from a brief

- Name the exact input the prompt will receive, such as a brief, a landing page link or a performance export

- Name the exact output shape, such as a headline set, a scan table in words or a weekly report summary

- Set the audience, the city, the language mix and the channel inside the job definition

- List what a good output must never do, such as invent a price, a contact or a result

- Decide if the job is drafting, judging, extracting or summarising, because each needs a different prompt shape

- Fix the length limit up front so the output stays usable without heavy editing

- Record the one example of a good past output the user already approved, when one exists

## Step 2 Build the prompt in layers

- Start with a role line that names the marketing job and the market, not a generic expert label

- Add a context block that carries the brand facts, the offer and the proven numbers only

- Add an input block with clear labels so pasted data never mixes with instructions

- Add a task block with numbered steps in the order the work should happen

- Add a rules block that bans invented metrics, contacts, links and claims

- Add a missing data rule that forces the word MISSING instead of a guess

- Add an output block that fixes headings, order and length

- Add a self check block that asks the model to verify links, numbers and names before answering

- Keep each layer short so the whole prompt stays easy to edit and reuse

- Store the prompt as a named template in your project folder with version and date in the file name

## Step 3 Build the three core systems

- For ad copy, build a prompt that takes a brief and returns angles first, then headlines, then primary text per angle

- For ad copy, force one angle per audience pain so variants do not repeat the same idea in new words

- For competitor scans, build a prompt that takes links and returns promise, offer, proof, price signal and call to action per rival

- For competitor scans, force a source line per rival so every claim can be traced to a page you opened

- For reporting, build a prompt that takes a GA4 or Ads export and returns what changed, why it likely changed and what to do next

- For reporting, ban causal claims the data cannot support and require a confidence word for each insight

- For reporting, fix the order as results first, then drivers, then actions, then open questions

- Chain the systems so a competitor scan feeds angles, and angles feed the ad copy prompt

- Add a final human review step after every chain, because the user approves copy before it goes live

- Test each system once on a real past task and compare the output with the result the user accepted

## Step 4 Tune and maintain the system

- Change one layer at a time when output drifts, so you know which change fixed it

- Keep a short failure log with the bad output, the cause and the rule you added

- Remove rules that no longer change the output, to keep the prompt lean and token minimal

- Version the template instead of overwriting it, so a working version can be restored

- Retire a prompt that needs more editing than writing from scratch

- Share the template with a one line note on when to use it and what input it needs

## Workflow

- Run the work in the order below and finish one stage before you start the next one.

- Follow the section titled Step 1 Define the job the prompt must do and complete its actions in full.

- Follow the section titled Step 2 Build the prompt in layers and complete its actions in full.

- Follow the section titled Step 3 Build the three core systems and complete its actions in full.

- Follow the section titled Step 4 Tune and maintain the system and complete its actions in full.

- Apply the judgement rules only after every stage above is done, then close with the checklist.

## Judgement rules

- Build a system only for a task the user repeats, and use a plain prompt for a true one off

- Do not add more layers when the real problem is missing or poor input data

- Do not let a prompt generate performance claims, prices or offers that are not in the input

- Prefer a shorter prompt that the user will actually reuse over a long prompt that looks complete

## Checklist

- Job, input and output shape written in one brief

- Role, context, input, task, rules and output layers all present

- Missing data rule forces the word MISSING

- Ban on invented metrics, contacts and links written into the rules block

- Template tested on one real past task

- Output compared with a user approved result

- Failure log started and version saved

- Template filed in your project folder with a clear name

- Self check step included before final output

- Token length kept as short as the job allows

## Worked example Meta ad copy system

- The user runs weekly Meta ads for luxury real estate in Gurgaon and rewrites the same brief each time

- You build a template that takes project, location, ticket size, audience and one proven proof point as input

- The prompt returns three angles first, which are lifestyle, investment and location advantage

- For each angle it returns two headlines and one primary text under a fixed word limit

- The rules block bans any price or possession claim that is not in the input brief

- The user approves angles before full copy is written, which saves tokens and rework

- You save the template as version two after the first live test improves headline quality

## Worked example weekly reporting system

- The user exports Meta Ads and GA4 numbers every Monday for a B2B client

- You build a reporting prompt that reads spend, leads, CPL and conversion rate by campaign

- The prompt returns results first, then the two largest drivers, then three actions for the week

- It must write MISSING when the export lacks a field instead of estimating a conversion rate

- It may cite the user proven benchmarks only as context and never as the client current result

- The user gets a report he can forward with no edits to numbers or claims

## Edge cases and missing data

- Write MISSING when data or access is unavailable and never estimate a number to fill the gap

- State exactly which input is missing, who owns it and what changes once it arrives

- Offer the alternate route in the same output so the user can choose without a second round

- Use a manual prompt in chat when no file storage or template tool is available, and paste the full template in the reply

- Use a public page read through the browser when account access is not available and label the result as public only

- Use a user supplied export, screenshot or PDF when a live account cannot be opened

- Pause the affected section only and finish every section that does not depend on the missing input

- Never treat a search snippet as proof when the full page could not be read

- Record a blocked or failed check as failed, not as a pass with a warning

- Close the output with an open items list that names each MISSING item once

## Related skills

- Run product-marketing before this skill so prompts carry real positioning and proof

- Run ad-creative after this skill when a prompt system produces angles that need finished creative

- Run ads after this skill when a reporting prompt needs live campaign structure to work on

- Run competitor-profiling beside this skill when a scan prompt needs a deeper rival profile

- Run analytics after this skill when a reporting prompt needs a clean GA4 or Looker Studio source

- Run token_saving beside this skill at all times to keep templates lean

## Verify before you hand over

- Reopen every link in the prompt system output and confirm it loads the page you described

- Check every number in the output against its source and remove any number with no source

- Check that no contact, email or phone appears unless a tool result or the user supplied it

- Check that each MISSING label is still true after your final read

- Read the output once for tone and remove hype, clutter and unsupported claims

- Confirm the output answers the exact question the user asked and nothing extra was added

- Confirm file paths, dates and brand names match the source character for character

- Hand over the finished output with a short summary of what was checked and what is still open

Inspired by the topic list of Corey Haines marketingskills
