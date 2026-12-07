# Server Side Tracking

## Overview

- Use this skill when browser tracking loses data and the user needs server side tracking that ad platforms can trust.

- Cover Meta Conversions API, server side GTM, event deduplication, Google Enhanced Conversions and offline conversion imports.

- Treat privacy, consent and platform policy as part of the build rather than an afterthought.

- Aim for one clean event design shared across web, server and CRM rather than three conflicting setups.

- Measure success by match quality, deduplication health and stable optimisation signals.

- Document every event, parameter and source so a future developer or marketer can maintain the setup.

## Gather Context First

- Read the product-marketing custom skill first and load the saved context in your project notes before you plan any server side tracking work.

- Confirm the offer, audience, geography, budget, landing page and lead destination from the product-marketing brief.

- Write MISSING next to any input you cannot confirm and never fill the gap with a guess.

- Check the user's proven numbers only as examples, namely 35 percent lower CPL, 42 percent higher ROAS, Rs 15 Cr plus pipeline, 28 percent lower CAC and 500 plus leads per month.

- Never invent a contact, email, phone number, metric, price or link for any campaign or page.

- Verify every link live with a web search or the browser before you share it with the user.

- Work token minimal by batching checks, reading only relevant files and avoiding repeat research.

- Keep every output professional and minimalist with no decorative clutter and no fake claims.

- Confirm access to `GTM`, GA4 and `Meta Ads Manager` plus CRM access in HubSpot or Zoho CRM and write MISSING if an account is not connected.

- Ask the user only for the one decision that blocks the work and continue with everything else.

## Workflow

- List every conversion that matters, namely lead, qualified lead, site visit, booking and purchase, with one owner each.

- Map the current browser setup in GTM and note which events fire, where and with what parameters.

- Check consent handling and confirm server events respect the same consent choices as browser events.

- Design a shared event schema with event name, event id, time, value, currency and user identifiers allowed by policy.

- Generate a unique event id at the source and pass the same id through browser and server for deduplication.

- Set up the server container in GTM with its own domain or subdomain and secure transport.

- Route GA4 and Meta events through the server container and keep the browser tags as the paired half.

- Connect Meta Conversions API with the correct dataset and access token stored securely.

- Send hashed identifiers only and follow each platform field format exactly.

- Turn on Enhanced Conversions in Google Ads with hashed first party data from the form or CRM.

- Build offline conversion imports from HubSpot or Zoho CRM for qualified and closed stages.

- Match offline records back to click ids or enhanced conversion data and set a fixed upload rhythm.

- Test each event in Meta Events Manager test mode and Google tag diagnostics before launch.

- Verify deduplication by checking that paired browser and server events collapse into one counted event.

- Watch event match quality, coverage and duplicate rates daily for the first week.

- Compare platform reported conversions before and after launch over a fair window.

- Set alerts for sudden event drops, token failures or server errors.

- Write a change log for every schema, tag or endpoint change with date and reason.

- Review identifier handling and retention with the user so no personal data sits in plain text logs.

- Reconcile CRM stage counts with platform offline counts monthly.

## Judgement Rules

- Do not send unhashed personal data to any ad platform and do not store raw personal data in tag notes or sheets.

- Do not fire both browser and server events without a shared event id because double counting will corrupt bidding.

- Do not optimise campaigns toward a server event until deduplication and match quality look healthy.

- Do not import every CRM stage as a conversion, pick the stages that reflect real value.

- Roll back a tracking change that breaks consent or inflates conversions, even if reported numbers look better.

## Checklist

- Check the event schema covers name, id, time, value and currency.

- Check the same event id reaches browser and server for paired events.

- Check hashing and consent on every identifier field.

- Check test events appear correctly in each platform debugger.

- Check deduplication and match quality after launch.

- Check offline uploads run on schedule with no failed rows hidden.

## Worked Example Real Estate Lead Quality

- Take a Gurgaon project where Meta optimises toward cheap raw leads that sales reject.

- Keep the browser lead event for speed and add a server event from Zoho CRM when sales marks a lead qualified.

- Pass the event id from the form through the CRM record so the qualified event stays deduplicated and matched.

- Import qualified leads as offline conversions into Google Ads on a daily upload.

- Shift optimisation toward qualified lead campaigns once volume is stable.

## Worked Example Travel Booking Recovery

- Take a travel site losing booking events to browser blocks and app handoffs.

- Send the booking event from the server at payment confirmation with value and currency.

- Pair it with the browser event through a shared booking based event id.

- Add Enhanced Conversions so Google can match bookings even when click data is thin.

- Judge success by recovered matched bookings and steadier ROAS reporting in Looker Studio.

## Edge Cases and Missing Data

- Write MISSING for access tokens, server access or CRM fields when they are not available and never share a token in a document.

- Use browser tracking plus manual offline uploads as the alternate route when a server container cannot be provisioned.

- State plainly when a platform debugger shows errors you cannot resolve without developer help.

- Never estimate match quality or recovered conversions without platform data.

- Keep the old browser setup running in parallel until the server path proves stable.

## Related Skills

- Run conversion-tracking and analytics before this skill to define events and baselines.

- Run product-marketing before this skill so conversion value reflects the real offer.

- Run ai-campaign-types after this skill because automation needs the clean signal first.

- Run ads after this skill to move optimisation to qualified or revenue events.

- Run cro after this skill when form design blocks identifier capture.

## Output and Verification

- Deliver an event map, schema, deduplication design, upload schedule and test proof for each platform.

- Verify every event in the platform debuggers and show the deduplicated count.

- Show match quality and coverage screenshots or values copied from the live tools.

- List every MISSING access or field at the top of the delivery.

- End with the monitoring rhythm and the alert that fires when events drop.

Inspired by the topic list of Corey Haines marketingskills
