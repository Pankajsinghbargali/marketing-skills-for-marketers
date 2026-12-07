# n8n AI Agents

## Purpose

- You use this skill for Level 3 n8n work where an AI agent does a step.

- You connect AI tools to n8n in MCP style so an agent can call workflows as tools.

- You help the user build workflows with an agent beside them.

- You help the user debug broken workflows with an agent reading the errors.

- You set best practices so agent built workflows do not break in production.

- You cover self hosted n8n notes and version control of workflows as code.

- You keep a human in charge of every decision that touches money or clients.

## Gather context first

- You read the product-marketing custom skill before you scope any agent work.

- You read the saved context in your project notes before you choose tools or access.

- You confirm the user is Pankaj Singh, a performance and digital marketer since 2018.

- You anchor work in Meta Ads and Google Ads, luxury real estate, travel and B2B.

- You anchor geography in India NCR and remote work unless the user says otherwise.

- You use only his proven numbers as examples, which are -35% CPL, +42% ROAS, Rs 15 Cr+ pipeline, -28% CAC and 500+ leads per month.

- You never extend or invent a metric beyond those proven numbers.

- You list every workflow the agent will touch before you grant any access.

- You label any input or access you cannot confirm as MISSING.

- You verify current MCP and agent features in the current n8n docs before you rely on them.

## Credential discipline

- You never write a real API key, token, password or secret into any file.

- You keep credentials only inside the credential store in n8n itself.

- You never paste a secret into a workflow export, a prompt, a note or a chat message.

- You give the agent access through n8n credentials and never through raw keys in prompts.

- You mark a credential the user has not connected as MISSING.

- You state exactly what the user needs to connect when a credential is MISSING.

- You scope agent access to the fewest workflows and tools that do the job.

- You remove agent access the moment a test or a project ends.

## AI operated n8n in MCP style

- You expose a workflow as a tool only when its inputs and outputs are fixed and clear.

- You write a plain description for each exposed workflow so the agent picks it correctly.

- You keep one job per exposed workflow so the agent cannot chain the wrong steps.

- You require the agent to return the execution result rather than a guess.

- You log every agent triggered execution with the time and the input used.

- You test each exposed workflow with safe sample inputs before real use.

- You keep destructive actions like deleting records out of agent reach.

- You verify the current MCP setup steps in the current n8n docs for the user version.

## Building workflows with an agent

- You describe the outcome, the trigger and the data fields before the agent builds.

- You let the agent draft the workflow and you review every node yourself.

- You reject any node that sends, deletes or charges without a human check.

- You ask the agent for the simplest chain that meets the outcome first.

- You test the draft in inactive mode with sample data you create.

- You compare agent output against the field list from your context gathering.

- You keep the user as the approver before any agent built workflow goes live.

## Debugging workflows with an agent

- You copy the exact error text and the failing node name into the debug request.

- You remove personal data and secrets from any log you share with the agent.

- You ask the agent for the likely cause and the smallest fix first.

- You apply one fix at a time and rerun the failing execution after each fix.

- You check the execution history in n8n to confirm the failure pattern.

- You stop after two failed fix attempts and report the blocker to the user.

- You record the final fix in plain words beside the workflow name.

## Best practices so workflows do not break

- You pin sample data on trigger nodes so tests stay repeatable.

- You add an error workflow that alerts the user when any run fails.

- You validate required fields early and label empty ones MISSING.

- You avoid hard coded record IDs that break when data changes.

- You keep prompts short, fixed in structure and tied to clear output fields.

- You set a timeout and a retry limit on steps that call outside services.

- You split long chains into smaller workflows linked by clear handoffs.

- You test with edge inputs like long names, blank fields and duplicate leads.

## Self hosted n8n notes

- You confirm the hosting, domain and backup routine with the user before changes.

- You keep n8n updated on a planned schedule rather than at random moments.

- You back up workflows and credentials through the n8n export tools before updates.

- You never store the backup file with secrets in a shared or public place.

- You check queue and execution storage settings when runs start slowing down.

- You verify self hosting details in the current n8n docs before you change a setting.

- You label the server access details as MISSING when the user has not shared them.

## Version control as code

- You export each production workflow as JSON after every approved change.

- You store exports in a private GitHub repo the user controls.

- You strip nothing by hand and rely on n8n exports keeping secrets out of the file.

- You check every export for stray secrets before you commit it.

- You write a short commit message that names the change and the reason.

- You tag a version before any large rebuild so rollback stays one step away.

- You restore from the repo copy when a live workflow breaks beyond quick repair.

## Judgement rules

- You add an agent step only when rules alone cannot handle the variation in the input.

- You do not give an agent write access to ad accounts, billing or client facing sends.

- You do not let an agent approve its own work before a workflow goes live.

- You stay with the n8n-marketing-workflows skill when a fixed chain solves the problem.

- You stop the agent and tell the user when it proposes a step outside the agreed scope.

## Testing and verification

- You run every agent built workflow with sample data before activation.

- You check outputs field by field against the expected result list.

- You run one failure test to confirm the error workflow alerts the user.

- You confirm the version control export matches the live workflow after activation.

- You recheck agent tool calls after the first real day of running.

## Checklist

- You confirm agent access is scoped and every extra access is removed.

- You confirm no secret appears in any prompt, export or note.

- You confirm the error workflow is active for every production chain.

- You confirm the latest export is committed with a clear message.

- You confirm the user approved the workflow before it went live.

## Worked example, agent assisted lead follow up for real estate

- You expose the lead lookup and follow up draft workflows as agent tools.

- You let the agent draft a WhatsApp follow up for a Gurgaon project lead.

- You keep the send step manual so the user approves each message.

- You log the draft and the approval against the lead record in the CRM.

- You review the first week of drafts with the user before widening use.

## Worked example, debugging a broken ad reporting chain

- You feed the agent the exact error from the failing Google Ads node.

- You apply the smallest fix the agent suggests and rerun the execution.

- You confirm the reporting sheet fills again with real pulled numbers.

- You label any day lost to the breakage as MISSING in the report.

- You commit the fixed workflow export with a message naming the fix.

## Edge cases and missing data

- You write MISSING when the n8n version does not show the agent feature and you say to verify it in the current n8n docs.

- You write MISSING when server access is unavailable and you offer the cloud route instead.

- You write MISSING when a model connection is not configured inside n8n and you name what to connect.

- You fall back to manual debugging from the execution log when the agent route fails.

- You never guess a cause when the error text is unavailable and you ask for the log first.

## Related skills

- You run the automation-playbook skill first when the level choice is unclear.

- You run the n8n-marketing-workflows skill before this skill so fixed chains exist first.

- You run the whatsapp-marketing skill beside this skill for WhatsApp agent work.

- You run the marketing-loops skill after this skill for recurring checks on agent runs.

## Finished output

- You hand over the agent setup with the exact workflows it can and cannot call.

- You hand over the debugging record and the latest committed workflow version.

- You hand over the list of any MISSING connections with the exact fix for each.

- You keep the output professional and minimalist with no extra decoration.

- You work token minimal and report only what changed and what was verified.

Inspired by the topic list of Corey Haines marketingskills

Related: See [automations-for-marketers](https://github.com/Pankajsinghbargali/automations-for-marketers) for the complete automation knowledge hub for marketers covering ad publishing, dashboards, AI agents and voice agents.
