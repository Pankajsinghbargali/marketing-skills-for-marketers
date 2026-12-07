# Marketing Loops

## Define a loop in the user's own terms

- Read the product-marketing custom skill and the user's saved context in your project notes and files in your project folder before you ask the user for background you already hold.

- Understand a loop as a marketing check that repeats on a fixed rhythm, has a clear trigger to act, remembers what it already did, and knows when to stop.

- Ask which outcome the loop protects, such as ad cost, lead quality, search visibility, client reporting, or follow up speed.

- Ask what the loop may do alone and what it must bring to the user for approval.

- Ask where the output should land, such as a file in your project folder, a Looker Studio view, or a short chat summary.

- Label any input you cannot obtain as MISSING and state what it blocks, instead of estimating it.

- Refuse to build a loop that only produces a report nobody acts on.

## Write the loop spec before scheduling anything

- Write the check rhythm, meaning how often the loop looks.

- Write the act condition, meaning the threshold that turns a look into an action.

- Write the single outcome the loop exists to move.

- Write the ordered steps the loop follows each run.

- Write the sanity check that runs before action, covering tracking health, data freshness, and whether a holiday or sale period explains the change.

- Write what the loop remembers between runs, including last run date, items already handled, and a cooldown so the same lead or keyword is not touched twice.

- Write the stop rule, covering when the loop skips, when it escalates to the user, and when it should be switched off.

- Write the output format and its location.

- Refuse to schedule a loop missing a sanity check, memory, or a stop rule, and name the missing piece.

## Use rhythms that match how Indian demand moves

- Check live ad accounts every morning on working days for spend pacing, cost per lead, and broken lead flow.

- Check lead quality with the sales team once a week, because daily quality judgements are noise on low volumes.

- Check search rankings and search console queries weekly, and content decay monthly.

- Check follow up speed and unworked leads daily for real estate and B2B pipelines, because delay kills those leads fastest.

- Add a festive season watch from the start of the Navratri to Diwali window and around year end, when real estate and travel demand shifts sharply.

- Add a month end lens for consumer offers, because enquiry quality in India changes across the month.

- Slow a loop down rather than adding more checks when its output keeps saying nothing changed.

## Set guardrails the user can trust

- Let a loop prepare drafts, lists, and alerts on its own.

- Gate anything that spends money, changes budgets, publishes content, or messages customers behind user approval.

- Set a spend and send ceiling for any loop that can act, and record it in the loop spec.

- Escalate at once when tracking breaks, spend jumps without leads, or a complaint or legal risk appears.

- Never let a loop invent a number, a contact, or a link to complete a report.

- Verify every link live with the browser before you share it and drop any link that fails to open.

- Keep a one step way for the user to pause the loop.

## Schedule it in Muse

- List existing jobs with `cron.list` before you add anything, so you never run the same loop twice.

- Create the job with `cron.add` only after the user approves the spec, the rhythm, and the guardrails.

- Write the complete loop spec into the job instructions, including the sanity check, memory file location, stop rule, and output location.

- Store loop memory in a file in your project folder so the next run can dedupe and respect cooldowns.

- Change a live loop with `cron.update` on the same job rather than creating a second job.

- Remove a retired loop with `cron.remove` and say that you removed it.

- Run the loop once by hand and show the user the real output before the schedule starts.

## Start small and prune hard

- Begin with the morning ad check and the weekly lead quality review, because those two protect the most money for the user.

- Add a weekly search and competitor watch only after the first two loops run cleanly for a month.

- Review every loop monthly for actions taken, false alarms, and time saved.

- Retire any loop that produced no action and no useful warning for two months.

- Keep the total loop count low enough that the user still reads every output.

- Use only these proven results as examples and never extend them: CPL down 35 percent, ROAS up 42 percent, Rs 15 Cr plus pipeline, CAC down 28 percent, and 500 plus leads per month.

- Ground tool advice in the user's working stack: GA4, GTM, Looker Studio, HubSpot, Zoho CRM, Mailchimp, Klaviyo, SEMrush, Surfer SEO, Meta Ads Manager, Meta Pixel, and WhatsApp.

- Work token minimal: batch checks, read narrowly, avoid repeat reads, and keep the final reply short.

## Workflow

- Run the work in the order below and finish one stage before you start the next one.

- Follow the section titled Define a loop in the user's own terms and complete its actions in full.

- Follow the section titled Write the loop spec before scheduling anything and complete its actions in full.

- Follow the section titled Use rhythms that match how Indian demand moves and complete its actions in full.

- Follow the section titled Set guardrails the user can trust and complete its actions in full.

- Follow the section titled Schedule it in Muse and complete its actions in full.

- Follow the section titled Start small and prune hard and complete its actions in full.

- Apply the judgement rules only after every stage above is done, then close with the checklist.

## Judgement Rules

- Automate a check only when the same decision repeats on a rhythm, and refuse to loop a task that needs fresh judgement every time.

- Do not let a loop change budgets, pause campaigns or message clients on its own, because loops report and Pankaj decides.

- Prune any loop whose output has not changed a decision in three runs, because noise trains the user to ignore all loops.

- Widen a loop window during festive peaks and major launches, because a normal week rule misreads the biggest weeks of the Indian year.

## Worked Examples

- Worked example one is a weekly Meta and Google check for a Gurgaon project that reports spend, cost per qualified lead and cost per site visit against the previous window.

- In that example the loop flags creative fatigue signals and landing page downtime, and it stops at a recommendation rather than touching the account.

- Facts, Hypotheses and Missing Data are kept apart in every loop report, in the same discipline as the ads skill.

- Worked example two is a monthly search and review loop for a local business that checks listing accuracy, new reviews and rival moves in Rewari and Bhiwadi.

- In that example the loop writes its findings to one running file so trends are visible across months.

## Edge Cases And Missing Data

- When a data source is unavailable on a run, the loop must report that source as MISSING and still deliver the rest, rather than failing silently.

- When a loop run lands on a holiday or a launch day, it should note the context beside the numbers instead of flagging a false alarm.

- When the same alert repeats three times with no action, the loop should escalate the wording once and then stop repeating it.

- When account access changes, the loop instructions must be updated the same week or the loop paused.

- When Pankaj is travelling or in a heavy delivery week, loops should batch into one summary rather than arriving one by one.

## What Finished Looks Like And How To Verify It

- A finished job is a loop spec with the question, the sources, the rhythm, the guardrails and the output format, plus the created schedule in Muse.

- Verify by running the loop once manually and checking the output against the source numbers.

- Confirm the loop cannot spend money, send messages or edit accounts by design.

- Hand over with the prune date and the decision each loop is meant to feed.

## Pre Delivery Checklist

- Check that each loop answers one repeating question.

- Check that guardrails forbid account changes and client messages.

- Check that MISSING handling is written into the loop instructions.

- Check that festive and launch context rules are included.

- Check that the first manual run matched the source data.

- Check that a prune or review date exists.

## Related Skills

- Run ads, analytics or directory-submissions first to define the numbers a loop will watch.

- Run product-marketing first for the targets and thresholds a loop compares against.

- Run marketing-ideas before this skill when a loop grows out of a winning manual check.

- Run marketing-council after this skill when loop findings force a big budget or strategy call.

Inspired by the topic list of Corey Haines marketingskills
