# Conversion Tracking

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

## Know the Indian Lead Journey

- Expect the real conversion to happen off the website, on a WhatsApp chat, a phone call, or a site visit days after the click.

- Treat the website enquiry as the start of tracking, not the end of it.

- Decide which offline stage is worth sending back to the ad platforms, usually qualified lead and site visit for real estate and advance payment for travel.

- Ask whether the CRM is HubSpot, Zoho, or a spreadsheet, because that decides how offline conversions get back.

- Ask what already sends data today, including any agency setup, native integration, or server-side tool, before you add anything.

## Set the Rules Before You Touch a Tag

- Fire events only on confirmed success, such as a form accepted by the server, a thank-you state, or a booking confirmed.

- Never count a button click as a conversion when the action after the click is what matters.

- Give every event one name, one trigger, and one owner, and write them down.

- Decide counting as one per user for lead events, so refreshes and repeat submits do not inflate the count.

- Agree the value rules for bookings, including whether tax, refund, and cancellation change the value sent back.

- Keep soft actions such as brochure views as secondary signals that never drive bidding.

## Wire the Browser Side Well

- Install Meta Pixel and the Google tag through GTM, and confirm the container is the live one.

- Turn on enhanced conversions and advanced matching with properly hashed details from the form.

- Capture and store click identifiers from Google and Meta in the CRM record at the moment of enquiry.

- Add a WhatsApp click event with the project or offer as a property, and treat it as a mid-funnel signal.

- Add call tracking with a number swap or a call recording tool where calls are a real sales route.

- Guard thank-you page events so a refresh, a bookmark, or a direct visit cannot fire them again.

## Add the Server Side Where It Pays

- Use Meta Conversions API when browser loss is costing real optimisation signal, and deduplicate with a shared event ID.

- Use offline conversion imports to send qualified leads, site visits, and bookings back to Google Ads and Meta on a fixed schedule.

- Prefer the CRM's own integration or a scheduled export over a fragile manual upload.

- Match on the stored click ID first, then on hashed phone and email, and record which match worked.

- Normalise Indian phone numbers to one format with the country code before hashing or uploading.

- State plainly when a tool or a third-party booking page blocks a clean setup, and name the workaround and its limit.

## Diagnose by Symptom

- When nothing records, check the container, the trigger, and the consent state in that order.

- When counts double, hunt for a second pixel, a native integration plus a tag, or a missing deduplication ID.

- When the platform shows fewer leads than the CRM, compare windows, then check click ID capture, then check ad blocker and browser loss.

- When leads record but campaigns do not learn, check whether the optimised event is the shallow one and whether volume at the deeper stage is enough.

- When values look wrong, check currency, tax treatment, and whether cancellations are ever reversed.

- Write each finding as observed, reported, or inferred, and never upgrade an inference into an observation.

## Prove It Works

- Run a real test enquiry with a marker name and phone number you can find later in the CRM.

- Watch the event arrive in GA4 DebugView, Meta Test Events, or the platform diagnostics screen, and note the time it took.

- Confirm the same test appears once, with the right source, campaign, and click ID attached.

- Ask the user to confirm the platform side when you cannot see their ad account, and give them the exact screen and the exact thing to look for.

- Close with a status line that separates built, firing, arrived, and still pending.

- List what will break this setup later, such as a form plugin update, a new landing page tool, or a consent banner change.

## Workflow

- Run the work in the order below and finish one stage before you start the next one.

- Follow the section titled Know the Indian Lead Journey and complete its actions in full.

- Follow the section titled Set the Rules Before You Touch a Tag and complete its actions in full.

- Follow the section titled Wire the Browser Side Well and complete its actions in full.

- Follow the section titled Add the Server Side Where It Pays and complete its actions in full.

- Follow the section titled Diagnose by Symptom and complete its actions in full.

- Follow the section titled Prove It Works and complete its actions in full.

- Apply the judgement rules only after every stage above is done, then close with the checklist.

## Judgement Rules

- Count a conversion once at the deepest real step you can verify, and refuse to fire the same enquiry into three platforms as three successes.

- Do not add server side tracking until the browser side is clean, because server events on a broken base only duplicate faster.

- Treat a count that jumps or falls sharply after a site change as a tracking fault until proven otherwise.

- Never send personal details such as phone numbers into a platform field that is not built and approved for it.

## Worked Examples

- Worked example one is a real estate funnel where a WhatsApp click, a lead form and a CRM site visit booking are set as separate events with one primary conversion for bidding.

- In that example test enquiries are fired from a phone and a laptop, and each is checked in `Meta Events Manager`, Google Ads and `GA4` before launch.

- Duplicates from a thank you page reload are found in testing and fixed before budget moves.

- Worked example two is a travel enquiry flow where advance payment is the bidding conversion and the itinerary request is kept as a secondary signal.

- In that example offline bookings are imported back from the CRM so paid media stops optimising for enquiries that never pay.

## Edge Cases And Missing Data

- When the website cannot be edited, use `GTM` where it is installed and mark any event that needs a developer as MISSING with the exact spec written out.

- When a client uses a third party booking or form tool, test inside that tool frame and report any event you cannot observe honestly.

- When iOS or browser restrictions cut signal, report the expected loss range from the platform diagnostics and avoid inventing a correction factor.

- When the CRM cannot send offline conversions, deliver a manual weekly upload sheet as the alternate route.

- When two pixels or tags are found on one site, document both, remove nothing without Pankaj approval, and flag the double count risk in writing.

## What Finished Looks Like And How To Verify It

- A finished job is a tracking map, the implemented events, and a test log showing each event seen once in each platform.

- Verify by placing real test enquiries end to end and matching them in the CRM.

- Confirm primary and secondary conversions are labelled so bidding follows the right one.

- Hand over with the known blind spots, such as calls that start outside the site.

## Pre Delivery Checklist

- Check that each conversion has one definition and one owner.

- Check that test events were seen once and only once per platform.

- Check that WhatsApp, call and form events are not double counted.

- Check that offline or CRM import status is stated or marked MISSING.

- Check that no personal data is sent to a wrong field.

- Check that the test log carries dates and devices used.

## Related Skills

- Run analytics before this skill when the event map and UTM convention do not exist yet.

- Run product-marketing first for the funnel steps that deserve conversion status.

- Run ads after this skill once the signal is proven, so budget follows clean data.

- Run attribution after this skill when platform and CRM counts still disagree for business reasons rather than tracking faults.

Inspired by the topic list of Corey Haines marketingskills
