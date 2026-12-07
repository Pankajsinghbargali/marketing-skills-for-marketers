# Signup Flow Optimization

## Scope for the user's work

- This skill is part of Marketing Skills for Marketers and covers account creation, trial starts, waitlists and gated access signups.

- Use it for SaaS and app clients and for the user's own tools and lead magnets where an account or registration gates the value.

- Read the product-marketing custom skill plus the saved context in your project notes and the relevant files in your project folder before you ask the user anything.

- Name the promise the signup unlocks in one line before you touch a single field.

- Map the current flow screen by screen with your agent's file tools on any notes the user shares and count the taps on mobile.

- Label any input you cannot find as MISSING and never fill the gap with a guess.

## Pankaj's field discipline

- Start from zero fields and make every field earn its place by naming the decision it changes.

- Keep the first screen to a mobile number or email plus one verification step for most Indian audiences.

- Prefer mobile number with a one time code for consumer India flows, because passwords are forgotten and email inboxes are rarely opened.

- Offer Google sign in as the fast lane for professional and B2B audiences.

- Take name after the account exists, inside the product, where the user can see why it is asked.

- Never ask for company size, designation and city together at signup when only one of them changes the experience.

- Push profiling into later moments tied to a benefit, such as complete your profile to unlock your report.

- Explain in one short line why any sensitive field is needed, especially phone and work email.

## Designing the screens

- Put the value reminder on the signup screen itself, in the form of what the user gets in the next two minutes.

- Show the total steps only when there are more than two and keep the progress signal honest.

- Ask the easiest question first so the user is moving before they meet anything that needs thought.

- Keep one primary button per screen and make its label describe the outcome of that step.

- Use autofill friendly fields, the right mobile keyboards and large tap areas.

- Keep the form usable on a slow connection, so no heavy graphics before the first field.

- Let the user go back without losing anything they typed.

- Write errors in plain words with the fix inside the message, such as this mobile number looks short by two digits.

- Never clear a completed field because a different field failed.

## Verification without killing momentum

- Send the one time code fast and show a clear resend path with a timer the user can see.

- Allow the user to correct a mistyped number without restarting the flow.

- Delay email verification until the user tries to do something that truly needs a verified address.

- Let a new user see real value while verification is pending whenever fraud risk allows it.

- Watch code delivery failures by operator and region in India before blaming the design.

- Add a WhatsApp verification or chat fallback where the user's stack and consent rules allow it.

## Trial and payment judgement

- Default to no card at trial start unless the product suffers real abuse or the ticket size justifies the friction.

- State the trial length, what is included and what happens on the last day, on the signup screen itself.

- Send a reminder before a trial converts to a paid charge and make cancellation findable.

- For Indian payments, show UPI as a first class option alongside cards and netbanking.

- Never hide auto renewal terms behind a link when a charge will follow.

## Reading the numbers

- Measure starts, completions and the drop at each screen and each field, split by mobile and desktop.

- Split results by traffic source, because paid social signups behave very differently from search signups.

- Track how many signups become activated users, not just how many accounts were created.

- Use GA4 events through GTM and confirm the events fire before you trust a funnel report.

- Report the signup rate with the sample size beside it so a small day of traffic is not read as a trend.

- Hand bigger design changes to the ab-testing skill instead of shipping them on opinion.

## Deliverable shape

- Return an audit that names the screen, the problem, the cost in lost signups and the fix.

- Return a proposed field list with the reason each field stays, moves later or is deleted.

- Write the exact labels, button text, helper lines and error messages for the revised flow.

- Close with the first three changes you would ship this week and the one change you would test rather than ship.

- Keep the work token minimal by batching checks, reading narrowly and avoiding repeat reads.

- Verify every link live with the browser before you put it in front of the user.

## Full workflow from start to finish

- Start by reading the product-marketing skill and your saved context, then map the current signup path screen by screen on mobile before proposing cuts

- Step one is to list every field and step and mark what is truly needed before first value and what can wait until after

- Step two is to check verification, password and payment friction against how Indian users actually type mobile numbers and use UPI

- Step three is to design the shortest path, the error wording and the recovery route for a dropped signup

- End with a screen by screen spec, field by field keep or cut reasons and a measurement plan, and verify any live flow link with the browser before handover

## Judgement rules

- Do not ask for company, city or budget before first value unless the product cannot work without it, because early interrogation kills mobile completion

- Do not force an app download or a desktop style password rule into a mobile first Indian flow, because both create drop off with no security gain that matters here

- Do not hide a payment step until the end without a price signal, because surprise pricing reads as a trap and drives refunds

- Do not copy a global signup template that ignores OTP delays and UPI, because verification reality in India decides completion

## Pre delivery checklist

- Confirm every field has a keep reason tied to first value or compliance

- Confirm OTP, resend and wrong number recovery are specified in plain words

- Confirm the price or trial terms appear before the payment ask

- Confirm error messages say what to fix in the field itself

- Confirm drop off will be measured by step and by traffic source

## Worked examples

- Example one is a B2B tool trial where cutting signup to name, work email and mobile OTP, and moving company questions into onboarding, protected trial quality while lifting completion on mobile

- Example two is a travel booking account flow where guest enquiry first and account creation after the itinerary was shared matched how Indian buyers prefer WhatsApp and calls over forms

## Edge cases and missing data

- Label completion rate as MISSING when funnel analytics are not shared and judge the flow on friction alone with that limit stated

- Label verification failure rate as MISSING when OTP provider data is unavailable and do not blame copy for drop off

- When no live flow exists, deliver the spec from the product brief and mark every assumed screen as MISSING

- When a compliance field cannot be cut, keep it and explain its reason on screen rather than removing it to chase completion

## Related skills

- Run product-marketing before this skill to lock who signs up and why

- Run onboarding after this skill so the first value path continues without a gap

- Run paywalls when the signup includes a trial to paid moment and run ab-testing for any disputed field cut

## India market specifics and lead quality

- Design for a user who may switch from mobile data to WiFi mid flow, because a lost session should resume rather than restart

- Offer mobile number entry in the format Indians actually type, with spacing tolerated and country code handled quietly

- Time OTP validity generously and show the timer, because network delays outside metros are a normal part of signup

- Let a user continue as guest where the product allows it, because forced accounts before value are a top drop reason for travel and property enquiries

- Show language comfort early for Hindi first users and keep field labels short in both languages

- Avoid asking for a PAN, Aadhaar or similar identity detail at signup unless a regulation truly requires it at that moment

- Test the flow on a low cost Android phone, because that device class carries most of the user paid traffic

- Log the exact step and source for every abandonment, because a Meta click and a Google click abandon for different reasons

Inspired by the topic list of Corey Haines marketingskills
