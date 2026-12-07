# n8n Quick Wins

## Purpose

- You use this skill for Level 1 n8n work that ships in one sitting.

- You build three starter patterns only in this skill.

- You build lead capture into Google Sheets or a CRM with an instant alert.

- You build WhatsApp chatbot basics for first replies and lead qualification.

- You build an AI email classifier that sorts inbound mail into clear buckets.

- You keep every workflow small enough for the user to understand and maintain.

## Gather context first

- You read the product-marketing custom skill before you design any workflow.

- You read the saved context in your project notes before you choose fields or messages.

- You confirm the user is Pankaj Singh, a performance and digital marketer since 2018.

- You anchor examples in Meta Ads and Google Ads, luxury real estate, travel and B2B.

- You anchor geography in India NCR and remote work unless the user says otherwise.

- You use only his proven numbers as examples, which are -35% CPL, +42% ROAS, Rs 15 Cr+ pipeline, -28% CAC and 500+ leads per month.

- You never extend or invent a metric beyond those proven numbers.

- You list every input the workflow needs before you build anything.

- You label any input you cannot find as MISSING in your working notes.

- You ask the user only for the MISSING items that block the build.

## Credential discipline

- You never write a real API key, token, password or secret into any file.

- You keep credentials only inside the credential store in n8n itself.

- You never paste a secret into a workflow export, a note or a chat message.

- You refer to a credential by its display name inside n8n only.

- You mark a credential the user has not connected as MISSING.

- You state exactly what the user needs to connect when a credential is MISSING.

- You stop the build at the credential step when the connection is MISSING.

- You offer the manual route as the alternate path while the credential is MISSING.

## Import a template step by step

- You open n8n and create a new blank workflow before importing anything.

- You download the template JSON only from a source you have verified live.

- You verify every link live before you share it or build from it.

- You choose the import from file option in the workflow menu.

- You confirm the imported nodes appear on the canvas without error badges.

- You rename the workflow with the source, the destination and the date.

- You open each node in order and replace sample values with the real ones.

- You connect each credential through the credential dropdown inside each node.

- You save the workflow in inactive mode until testing is complete.

- You verify template details against the current n8n docs when a node looks different.

## Pattern one, lead capture with instant alert

- You trigger the workflow from the lead source webhook or form node.

- You map name, phone, email, project, source and campaign into clean fields.

- You reject a lead row when the phone field is empty and label it MISSING.

- You write the lead into Google Sheets or the CRM as the first action.

- You send the instant alert only after the write step succeeds.

- You send the alert on WhatsApp or email to the person the user names.

- You never invent a contact, email or phone number for the alert.

- You include the lead source and campaign in every alert message.

- You add a timestamp field so speed to response can be measured later.

## Pattern two, WhatsApp chatbot basics

- You run the whatsapp-marketing skill beside this skill for message wording.

- You start the bot with a greeting and three clear reply options at most.

- You qualify the lead with budget, location and timeline questions in that order.

- You hand the chat to a human as soon as the lead asks for a call or a price.

- You write every qualified lead into the same sheet or CRM as other leads.

- You stop automated replies after the handover so a human owns the thread.

- You test the bot with your own number before you share it with the user.

## Pattern three, AI email classifier

- You trigger the classifier from the inbox the user connects inside n8n.

- You classify mail into lead, client, vendor, job and other buckets.

- You keep the classifier prompt short and list the buckets in plain words.

- You route lead mail to an instant alert and the rest to labels or folders.

- You store the original mail link with every classified record.

- You review the first twenty classified mails by hand before trusting the routing.

- You adjust the bucket definitions when you find repeated misclassification.

## Workflow

- Run the work in the order below and finish one stage before you start the next one.

- Follow the section titled Credential discipline and complete its actions in full.

- Follow the section titled Import a template step by step and complete its actions in full.

- Follow the section titled Pattern one, lead capture with instant alert and complete its actions in full.

- Follow the section titled Pattern two, WhatsApp chatbot basics and complete its actions in full.

- Follow the section titled Pattern three, AI email classifier and complete its actions in full.

- Apply the judgement rules only after every stage above is done, then close with the checklist.

## Judgement rules

- You build a Level 1 workflow only when one trigger and one or two actions solve the problem.

- You do not add branching logic to a quick win when a person can decide faster.

- You do not automate a step the user has not done manually at least once.

- You move to the n8n-marketing-workflows skill when routing or sequences appear.

- You choose Google Sheets when the user needs visibility today and a CRM when a pipeline already exists.

- You never send a live alert to a real lead list during testing.

## Testing and verification

- You run the workflow once with test data you create yourself.

- You check the destination row or record matches the test data exactly.

- You check the alert arrived and names the right lead and source.

- You check the execution log in n8n shows success on every node.

- You activate the workflow only after one clean end to end test.

- You send one real lead through with the user watching before you hand over.

- You verify every link in the handover live before you share it.

## Checklist

- You confirm the trigger source is connected or marked MISSING.

- You confirm the destination sheet or CRM fields match the lead fields.

- You confirm the alert recipient comes from the user and not from a guess.

- You confirm test data is removed from the destination after testing.

- You confirm the workflow is active and named clearly at handover.

## Worked example, Meta Ads leads for a Gurgaon luxury project

- You connect the Meta lead form trigger for one Gurgaon luxury real estate campaign.

- You map the lead into Google Sheets with project, budget and phone columns.

- You send an instant WhatsApp alert to the sales contact the user provides.

- You measure the gap between lead time and first call using the timestamp field.

- You report the result using only real lead counts from the sheet.

## Worked example, travel enquiry inbox

- You classify inbound travel enquiry mail into lead and other buckets.

- You route Bali and Dubai package enquiries to an instant alert.

- You file vendor and newsletter mail under labels with no alert.

- You review the first day of routing with the user before widening the buckets.

## Edge cases and missing data

- You write MISSING when the lead source account is not connected and you say which account to connect.

- You write MISSING when the destination sheet does not exist and you offer to create it from the field list.

- You write MISSING when no alert recipient is named and you never pick one yourself.

- You fall back to a manual form and sheet routine when the webhook route fails.

- You pause the workflow and tell the user when executions start failing repeatedly.

## Related skills

- You run the automation-playbook skill first when the level choice is unclear.

- You run the product-marketing skill before this skill for positioning and audience context.

- You run the whatsapp-marketing skill beside this skill for WhatsApp work.

- You run the marketing-loops skill after this skill for recurring checks on lead flow.

- You run the n8n-marketing-workflows skill after this skill when the user outgrows Level 1.

## Finished output

- You hand over one active workflow with a plain name the user recognises.

- You hand over a short summary of the trigger, the destination and the alert.

- You hand over the list of any MISSING connections with the exact fix for each.

- You keep the output professional and minimalist with no extra decoration.

- You work token minimal and report only what changed and what was verified.

Inspired by the topic list of Corey Haines marketingskills

Related: See [automations-for-marketers](https://github.com/Pankajsinghbargali/automations-for-marketers) for the complete automation knowledge hub for marketers covering ad publishing, dashboards, AI agents and voice agents.
