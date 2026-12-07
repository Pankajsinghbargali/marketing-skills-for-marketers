# n8n Marketing Workflows

## Purpose

- You use this skill for Level 2 n8n work with several connected steps.

- You build lead routing into HubSpot or Zoho CRM.

- You build ad reporting automation for Meta Ads and Google Ads.

- You build email sequences that react to lead behaviour.

- You build SEO monitoring that flags ranking and page changes.

- You build social scheduling that queues approved posts on time.

- You treat every chain as a system the user will run every week.

## Gather context first

- You read the product-marketing custom skill before you design any chain.

- You read the saved context in your project notes before you choose tools or fields.

- You confirm the user is Pankaj Singh, a performance and digital marketer since 2018.

- You anchor work in Meta Ads and Google Ads, luxury real estate, travel and B2B.

- You anchor geography in India NCR and remote work unless the user says otherwise.

- You use his stack, which is GA4, GTM, Looker Studio, HubSpot, Zoho CRM, Mailchimp, Klaviyo, SEMrush and Surfer SEO.

- You use only his proven numbers as examples, which are -35% CPL, +42% ROAS, Rs 15 Cr+ pipeline, -28% CAC and 500+ leads per month.

- You never extend or invent a metric beyond those proven numbers.

- You map the full chain on paper before you open n8n.

- You label any input you cannot find as MISSING in your working notes.

## Credential discipline

- You never write a real API key, token, password or secret into any file.

- You keep credentials only inside the credential store in n8n itself.

- You never paste a secret into a workflow export, a note or a chat message.

- You refer to each credential by its display name inside n8n only.

- You mark a credential the user has not connected as MISSING.

- You state exactly what the user needs to connect when a credential is MISSING.

- You build the rest of the chain with stand in free nodes while a credential is MISSING.

- You never test a live send with a credential borrowed from another account.

## Design the chain

- You give the chain one trigger and one clear business outcome.

- You order the steps as capture, clean, route, act and report.

- You add a dedupe step before any CRM write so repeat leads merge.

- You add a validation step that labels empty phone or email fields as MISSING.

- You add an error branch that alerts the user instead of failing silently.

- You keep each workflow under one screen of nodes where you can.

- You name every node by its action so the user can read the chain cold.

- You verify node behaviour against the current n8n docs when a setting looks unfamiliar.

## Lead routing into HubSpot or Zoho

- You route by source first, then by project or service, then by geography.

- You assign Gurgaon and NCR real estate leads to the pipeline the user names.

- You never invent an owner, email or phone number for routing.

- You write the routing reason onto the CRM record for later audit.

- You create the contact before the deal so no deal floats without a person.

- You update an existing contact instead of creating a duplicate.

- You send the assignee an instant WhatsApp or email alert after routing.

- You log unrouted leads into a holding list the user reviews daily.

## Ad reporting automation

- You pull spend, leads, CPL and ROAS from Meta Ads and Google Ads on a fixed schedule.

- You write daily numbers into Google Sheets in one row per campaign per day.

- You feed the same sheet into Looker Studio so the dashboard stays current.

- You compare each day against the account target the user sets.

- You alert the user when CPL rises sharply or spend stops delivering leads.

- You never fill a reporting gap with an estimate and you label the gap MISSING.

- You keep raw exports untouched and do all cleaning in a second tab or step.

## Email sequences

- You trigger sequences from CRM stage changes rather than from time alone.

- You write the first follow up for speed, with a clear single next step.

- You space later messages wider and stop the sequence on any reply.

- You build sequences in Mailchimp or Klaviyo and let n8n move leads between stages.

- You keep one goal per message and one call to action per message.

- You test every sequence on the user first before any lead receives it.

## SEO monitoring

- You check target pages and keywords on a weekly schedule.

- You pull ranking and page data from SEMrush where the account is connected.

- You flag pages that drop out of the top results or lose traffic sharply.

- You pair Surfer SEO notes with the flagged pages for the fix list.

- You write findings into a sheet the user reviews in one sitting.

- You never report a ranking you did not pull in the current run.

## Social scheduling

- You queue only posts the user has approved in final form.

- You schedule to the calendar slots the user already uses for each platform.

- You attach the final creative file and caption with every queued post.

- You stop the queue and alert the user when a post fails to publish.

- You verify every link in a scheduled post live before it enters the queue.

## Judgement rules

- You build a Level 2 chain only when the steps must happen in order without a person.

- You do not automate routing rules the user changes every week by hand.

- You do not connect a second CRM when one CRM already holds the pipeline.

- You move to the n8n-ai-agents skill when a step needs judgement rather than rules.

- You keep reporting read only so automation never edits a live campaign by accident.

- You never let a sequence keep sending after a lead replies or opts out.

## Testing and verification

- You test the chain with three test leads covering each routing branch.

- You check the CRM record, the alert and the report row for each test lead.

- You check the error branch by sending one lead with a MISSING phone field.

- You run the reporting pull once and match totals against Ads Manager by hand.

- You activate the chain only after every branch passes once.

- You recheck the chain after the first real day of running.

## Checklist

- You confirm every credential is connected or marked MISSING.

- You confirm dedupe and validation steps sit before every CRM write.

- You confirm the error branch alerts a real person the user named.

- You confirm test records are deleted from the CRM after testing.

- You confirm the reporting sheet matches Ads Manager totals for one day.

## Worked example, real estate lead routing in NCR

- You capture Meta Ads and Google Ads leads for Gurgaon and NCR projects into one trigger.

- You dedupe on phone number and route by project into Zoho CRM.

- You alert the named sales contact on WhatsApp within minutes of capture.

- You move warm leads into a Mailchimp follow up sequence by CRM stage.

- You report daily CPL by campaign into the shared reporting sheet.

## Worked example, weekly travel ad reporting

- You pull Meta Ads and Google Ads numbers for travel campaigns every morning.

- You write spend, leads and ROAS into Google Sheets for Looker Studio.

- You alert the user when a destination campaign stops producing leads.

- You label any day with no data pull as MISSING instead of estimating it.

## Edge cases and missing data

- You write MISSING when a CRM account is not connected and you name the CRM to connect.

- You write MISSING when the ad account access is absent and you offer a manual export route.

- You write MISSING when a routing owner is unnamed and you hold leads in the review list.

- You pause only the failing branch when one platform pull fails and the rest still run.

- You tell the user the same day when a chain fails twice in a row.

## Related skills

- You run the automation-playbook skill first when the level choice is unclear.

- You run the n8n-quick-wins skill before this skill when the basics are not live yet.

- You run the whatsapp-marketing skill beside this skill for WhatsApp alerts and follow up.

- You run the marketing-loops skill after this skill for recurring checks on the chains.

- You run the n8n-ai-agents skill after this skill when a chain needs an agent step.

## Finished output

- You hand over the active chains with a one line purpose for each.

- You hand over the routing map and the reporting schedule in plain words.

- You hand over the list of any MISSING connections with the exact fix for each.

- You keep the output professional and minimalist with no extra decoration.

- You work token minimal and report only what changed and what was verified.

Inspired by the topic list of Corey Haines marketingskills

Related: See [automations-for-marketers](https://github.com/Pankajsinghbargali/automations-for-marketers) for the complete automation knowledge hub for marketers covering ad publishing, dashboards, AI agents and voice agents.
