# Analytics Tracking

## Who This Serves

- This skill is part of Marketing Skills for Marketers.

- Read the product-marketing custom skill and the user's saved context in your project notes and files in your project folder before you ask anything.

- Ask for missing inputs once, in one batch, and keep working with what you have instead of stalling.

- Work token-minimal by batching checks, reading only what the task needs, and skipping repeat reads.

- Keep every output professional and minimalist, in plain words the user can act on the same day.

- Verify every link live with the browser before you share it.

- Never invent a contact, email, phone number, metric, or link, and never make a fake claim.

- Label any unavailable input MISSING instead of guessing or estimating it.

- The user is Pankaj Singh, a performance and digital marketer working since 2018 for luxury real estate, travel, and B2B clients, based in India (NCR), working remotely, with an MBA in Marketing and a BCA.

- His working stack is Meta Ads Manager, Meta Pixel, Google Ads, GA4, GTM, Looker Studio, HubSpot, Zoho CRM, Mailchimp, Klaviyo, SEMrush, Surfer SEO, and WhatsApp.

## Start From the Client Question

- Ask what decision the report must drive, such as shifting budget, fixing a page, or proving a channel works.

- List the five or six numbers that answer that question and refuse to track the rest for now.

- Agree the definitions in writing, especially what counts as a lead, a qualified lead, and a site visit.

- Note who reads the report and how often, because a founder dashboard and a weekly media review are different products.

- Record the timezone as Asia/Kolkata in every setup and report, and flag any tool set to another zone.

## Design the Event Map

- Map the journey in order: page view, project or package view, brochure or price request, enquiry submit, WhatsApp click, call click, site visit booked, site visit done, booking or deal.

- Give each step one event name in lowercase snake case and write what triggers it in plain words.

- Attach properties that help a decision, such as project, location, source, campaign, device, and page.

- Keep personal details out of properties, and send identifiers only through approved matching features.

- Mark which events are key events in GA4 and which are only diagnostic.

- Keep a shared sheet as the single event map, and update it the same day any event changes.

## Set Up GTM Cleanly

- Use one container per property or brand where possible, and name tags, triggers, and variables so a stranger can read them.

- Push a tidy data layer event from the site instead of scraping button text with click triggers.

- Use workspaces for changes and preview every change on the live site before publishing.

- Version every publish with a short description of what changed and why.

- Remove dead tags for old pixels and old agencies, because leftover tags are the most common cause of double counting in Indian client accounts.

- Check for duplicate containers after a website redesign or a developer change.

## Make UTMs Boring and Consistent

- Fix one pattern for source, medium, and campaign and write it down where the whole team can see it.

- Use lowercase only and hyphens between words, and never let two spellings of the same source exist.

- Name campaigns by offer, month, and audience so a report reads itself a year later.

- Give every offline and partner placement its own link, including hoardings with QR codes, channel partner shares, and WhatsApp broadcasts.

- Use a separate medium value for WhatsApp, for partner shares, and for organic social so they never blend into one bucket.

- Test the final URL after any shortener or redirect, and confirm the parameters survive to the landing page.

## Build Dashboards People Actually Read

- Put the decision numbers on the first Looker Studio screen: spend, leads, qualified leads, cost per qualified lead, site visits, and bookings.

- Put channel and campaign detail on later screens, not on the opening view.

- Show this period against the previous period on every chart, and label both windows.

- Add a data quality strip that shows the share of leads with no source, because that number tells the user how much to trust the rest.

- Pull ad spend and CRM stages into the same view so media and sales finally argue about one table.

- Keep the design minimalist, with few colours, no decorative charts, and numbers large enough to read on a phone.

## Calculate Honestly

- Compute rates only from matching windows, so spend and results in a rate always cover the same dates.

- Calculate from the exported rows with a script or a spreadsheet formula, never by adding numbers in your head.

- Reconcile the dashboard lead total against the CRM lead total for the same window and explain the difference.

- Report a segment with its own figures and never let a blended total answer a segment question.

- Label incomplete periods as partial, especially the current month and the last few days.

- When two numbers disagree, show both, name the likely cause, and mark the unresolved part MISSING.

## Audit and Maintain

- Run a monthly check for duplicate events, broken triggers, unlabelled sources, and direct traffic that is really untagged paid traffic.

- Test forms, WhatsApp buttons, and call buttons yourself after every site change.

- Watch for a sudden rise in direct or unassigned traffic after a redesign, a new landing page tool, or a consent banner change.

- Keep consent mode and privacy settings in line with the markets the client sells into.

- Save the tracking plan and the audit notes in your project folder so the next session starts from evidence.

## Workflow

- Run the work in the order below and finish one stage before you start the next one.

- Follow the section titled Start From the Client Question and complete its actions in full.

- Follow the section titled Design the Event Map and complete its actions in full.

- Follow the section titled Set Up GTM Cleanly and complete its actions in full.

- Follow the section titled Make UTMs Boring and Consistent and complete its actions in full.

- Follow the section titled Build Dashboards People Actually Read and complete its actions in full.

- Follow the section titled Calculate Honestly and complete its actions in full.

- Follow the section titled Audit and Maintain and complete its actions in full.

- Apply the judgement rules only after every stage above is done, then close with the checklist.

## Judgement Rules

- Do not build a dashboard before the client question and the decision it feeds are written down, because a pretty report nobody acts on is waste.

- Never report a metric whose event definition you have not checked in `GA4` debug or test mode.

- Keep one naming convention for events and UTMs even when a client asks for a quick exception, because exceptions become the data.

- Stop and fix tracking before interpreting a sudden drop, because a broken tag and a real demand fall look identical in a chart.

## Worked Examples

- Worked example one is a Looker Studio view for a Gurgaon real estate client that leads with cost per site visit and cost per qualified lead, with raw lead count pushed below the fold.

- In that example UTMs separate Meta prospecting, Meta retargeting and Google brand search, so no channel borrows credit from another.

- The event map covers enquiry, WhatsApp start, call click, site visit booked and booking, in funnel order.

- Worked example two is a B2B service funnel where the dashboard tracks discovery calls booked from the site, and form fills without a call are labelled early interest only.

- In that example a weekly check compares `GA4` totals with the CRM and flags any gap beyond the agreed tolerance.

## Edge Cases And Missing Data

- When `GTM` access sits with the client developer, deliver the event map and tag spec ready to implement and mark live status as MISSING.

- When historical data is broken by a past migration, start the clean reporting line at the fix date and never blend the two periods.

- When a client has no CRM to reconcile against, reconcile `GA4` against platform reports and state that the money count is unverified.

- When consent or ad blocker loss is high, report the loss as a known blind spot rather than scaling numbers up by a guess.

- When a page redesign is planned, snapshot current event coverage first so lost events are spotted in the first week.

## What Finished Looks Like And How To Verify It

- A finished job is an event map, a UTM convention sheet, a working dashboard and a short note on what each number can and cannot prove.

- Verify by firing every key event in test mode and watching it land once in `GA4`.

- Confirm dashboard totals match the source for the same window before handover.

- Hand over with the maintenance rhythm and the owner for naming discipline.

## Pre Delivery Checklist

- Check that the client question is written at the top of the deliverable.

- Check that every event fired once in testing and was seen in `GA4`.

- Check that UTM naming is consistent across Meta, Google and WhatsApp links.

- Check that dashboard headline metrics are quality metrics, not raw volume.

- Check that known blind spots are named in writing.

- Check that no metric is reported from an unverified definition.

## Related Skills

- Run product-marketing first for the funnel stages and the offer names used in events.

- Run conversion-tracking alongside this skill when platform conversion counts must match `GA4`.

- Run attribution after this skill when clean data exists and the question becomes channel credit.

- Run ads after this skill when the dashboard is live and budget calls need trusted numbers.

Inspired by the topic list of Corey Haines marketingskills
