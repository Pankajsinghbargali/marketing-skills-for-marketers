# Signup Flow Optimization

## Scope for the user's work

- This skill is part of Marketing Skills for Marketers and covers account creation, trial starts, waitlists and gated access signups.

- Use it for SaaS and app clients and for the user's own tools and lead magnets where an account or registration gates the value.

- Read the product-marketing custom skill plus the saved context in ~/MEMORY.md and the relevant files under ~/workspace before you ask the user anything.

- Name the promise the signup unlocks in one line before you touch a single field.

- Map the current flow screen by screen with `muse.read` on any notes the user shares and count the taps on mobile.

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

- Verify every link live with `browser.open` before you put it in front of the user.

Inspired by the topic list of Corey Haines marketingskills.
