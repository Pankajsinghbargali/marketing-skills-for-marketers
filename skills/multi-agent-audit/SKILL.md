# Multi Agent Audit

## When to use this skill

- Use this skill when one website needs a full audit across several crafts and time matters

- Use this skill before a big pitch, a redesign or a quarterly planning cycle

- Use this skill when a single pass audit would be too shallow in each craft

- Do not use this skill for a single page question that one focused skill can answer faster

- Do not use this skill when the user has not approved the extra token cost of parallel work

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

## Step 1 Scope the audit and split the work

- Confirm the website, the business goal, the market and the audit date with the user

- Fix the four workstreams as SEO, ads and tracking, copy and conversion, and social and brand

- Write one shared brief that every subagent receives, with brand facts, audience, goal and proven numbers only

- Give each workstream a fixed question list so outputs can be merged without overlap

- Give each workstream the same evidence rule, which is cite the page or tool result behind every claim

- Give each workstream the same missing data rule, which is write MISSING and never estimate

- Set a word limit and a findings limit per workstream so the merge stays readable

- Set the merge owner as the main Muse run, never a subagent, so judgement stays in one place

- Record the plan in your project folder before spawning any subagent

## Step 2 Spawn and brief the subagents

- Spawn one subagent per workstream through `subagent.spawn` in the same round so they run in parallel

- Pass the shared brief, the workstream question list and the output format in each spawn call

- Tell the SEO subagent to cover index health, intent, technical leaks and content gaps

- Tell the ads subagent to cover landing page fit, tracking signals, offer match and funnel friction from public evidence

- Tell the copy subagent to cover headline clarity, proof, voice, calls to action and trust gaps

- Tell the social subagent to cover profile consistency, content themes, proof reuse and engagement signals in public

- Ban every subagent from inventing contacts, metrics, links or account data it cannot see

- Require every subagent to end with its own MISSING list and its top three fixes

- Give each subagent a clear stop rule for login walls, paywalls and blocked pages

- Keep the main run free during the wait so the user can still ask questions

## Step 3 Collect and quality check the returns

- Check each return against its question list and note any question left unanswered

- Reject or return any finding that has no evidence, no source or an invented number

- Mark conflicting findings between workstreams instead of silently picking one side

- Check that each MISSING list is honest and that no estimate replaced a missing value

- Normalise severity words across returns so a high in one craft means the same as high in another

- Remove duplicate findings that two workstreams raised about the same page element

- Keep the strongest version of a duplicate and credit both workstreams in the merge note

- List any workstream that failed or timed out and decide whether to rerun it once or report the gap

## Step 4 Merge into one report

- Open the report with the goal, the scope, the date and the one line verdict

- Merge findings into themes that cut across crafts, such as trust, clarity, speed and follow up

- Order themes by revenue impact, not by workstream order

- Give every theme a problem, evidence, impact and fix in that order

- Add a quick wins list that can ship this week with no developer help

- Add a thirty day and a ninety day action plan with owners where the user named them

- Add one combined MISSING appendix so the user sees every gap in one place

- Add a conflicts section that states each disagreement and the check that would settle it

- Close with the three moves that matter most and the result each one should change

- Save the merged report in your project folder and keep the raw subagent returns in a subfolder for reference

## Workflow

- Run the work in the order below and finish one stage before you start the next one.

- Follow the section titled Step 1 Scope the audit and split the work and complete its actions in full.

- Follow the section titled Step 2 Spawn and brief the subagents and complete its actions in full.

- Follow the section titled Step 3 Collect and quality check the returns and complete its actions in full.

- Follow the section titled Step 4 Merge into one report and complete its actions in full.

- Apply the judgement rules only after every stage above is done, then close with the checklist.

## Judgement rules

- Spawn parallel subagents only when the workstreams are truly independent and the merge gain beats the token cost

- Do not let four reports reach the user unmerged, because synthesis is the whole point of this skill

- Do not average away a strong finding from one craft just because other crafts did not mention it

- Rerun a failed workstream once at most, then report the gap honestly instead of looping

## Checklist

- Scope, goal, market and date confirmed with the user

- Shared brief written with facts and proven numbers only

- Four workstreams spawned in parallel through `subagent.spawn`

- Evidence and MISSING rules given to every subagent

- Returns checked for evidence, duplicates and conflicts

- Merged report ordered by revenue impact

- Quick wins, thirty day and ninety day plans included

- Combined MISSING appendix included

- Raw returns saved beside the merged report

- Token cost and time taken noted for the user

## Worked example Gurgaon real estate website

- The user wants a full audit of a Gurgaon luxury real estate website before a relaunch

- You spawn four subagents covering SEO, ads fit, copy and social in one parallel round

- The SEO return finds thin location pages and the copy return finds the same pages lack proof and price clarity

- The ads return flags a promise mismatch between campaign angles and the landing page headline

- The social return finds strong project content that the website never reuses as proof

- You merge the overlap into one trust and clarity theme and rank it first

- The report closes with rebuilt location pages, matched ad promises and reused social proof as the top three moves

## Worked example travel brand audit

- A travel brand asks why enquiries fell while traffic held steady

- The SEO return shows intent drift toward blog content and the copy return shows package pages hide conditions

- The ads return cannot see account data and honestly lists spend and conversion data as MISSING

- The social return finds traveller stories that never reach the package pages

- You merge the findings into a conversion trust theme instead of blaming traffic

- The ninety day plan rebuilds package pages with clear inclusions, proof and a WhatsApp enquiry path

## Edge cases and missing data

- Write MISSING when data or access is unavailable and never estimate a number to fill the gap

- State exactly which input is missing, who owns it and what changes once it arrives

- Offer the alternate route in the same output so the user can choose without a second round

- Merge the completed workstreams and label the failed workstream as MISSING in the report when one subagent fails or times out

- Use a public page read through the browser when account access is not available and label the result as public only

- Use a user supplied export, screenshot or PDF when a live account cannot be opened

- Pause the affected section only and finish every section that does not depend on the missing input

- Never treat a search snippet as proof when the full page could not be read

- Record a blocked or failed check as failed, not as a pass with a warning

- Close the output with an open items list that names each MISSING item once

## Related skills

- Run product-marketing before this skill so every subagent shares the same positioning brief

- Run brand-design-context before this skill so the social and copy workstreams judge against the brand file

- Run seo-audit, ads, copywriting and social as the deep single craft skills beside this audit when a theme needs more depth

- Run seo-roast after this skill when the user wants the merged findings delivered in a blunt style

- Run cro after this skill to turn merged conversion themes into a test plan

- Run marketing-council after this skill when the user wants a debate on the merged priorities

## Verify before you hand over

- Reopen every link in the merged audit output and confirm it loads the page you described

- Check every number in the output against its source and remove any number with no source

- Check that no contact, email or phone appears unless a tool result or the user supplied it

- Check that each MISSING label is still true after your final read

- Read the output once for tone and remove hype, clutter and unsupported claims

- Confirm the output answers the exact question the user asked and nothing extra was added

- Confirm file paths, dates and brand names match the source character for character

- Hand over the finished output with a short summary of what was checked and what is still open

Inspired by the topic list of Corey Haines marketingskills
