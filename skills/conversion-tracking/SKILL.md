# Conversion Tracking

## Who This Serves

- This skill is part of Marketing Skills for Marketers.

- Read the product-marketing custom skill and the user's saved context in ~/MEMORY.md and ~/workspace files before you ask anything.

- Ask for missing inputs once, in one batch, and keep working with what you have instead of stalling.

- Work token-minimal by batching checks, reading only what the task needs, and skipping repeat reads.

- Keep every output professional and minimalist, in plain words the user can act on the same day.

- Verify every link live with `browser.open` before you share it.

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

Inspired by the topic list of Corey Haines marketingskills. This is original work, not a copy.
