# Schema

## Why Pankaj Bothers With Schema

- You add structured data so search engines and AI tools can state the business, its location, its offer, and its price without guessing.

- Read the product-marketing custom skill and the user's saved context in your project notes and files in your project folder before you write markup.

- Ask the user what the page actually contains and which result or answer the markup is meant to support.

- Work token-minimal by templating markup once per page type instead of hand writing it page by page.

- Label any field you cannot source from the page or the business as MISSING and leave it out rather than inventing a value.

## The One Rule That Protects The Client

- Mark up only what a visitor can see on the page, in the same words and numbers, because a mismatch is both a policy risk and a trust risk.

- Never add ratings, reviews, prices, or offers that do not exist on the page and in the business.

- Never copy a competitor's rating or a portal's price into a client's markup.

- Update markup in the same release as a price, address, or offer change, and treat stale schema as a bug.

- Keep one source of truth for name, address, phone, and opening hours across schema, the footer, and the Google Business Profile.

## Choose Markup By Page Type In His World

- Use Organization or a suitable LocalBusiness type on the company or office page, with the real trading name, logo, and contact route.

- Use RealEstateListing or Product style markup carefully on project pages only where the visible page carries the price, configuration, and location being described.

- Use Article or BlogPosting on guides and locality content, with a named author, a real publish date, and an honest modified date.

- Use BreadcrumbList on deep pages so the hierarchy you designed shows up in results and matches the URL path.

- Use Event markup for genuine launches, webinars, and site visit events with a real date, place, and organiser.

- Use FAQ markup only for questions and answers printed on the page, and tell the user plainly that Google no longer shows FAQ rich results, so the value now is clarity for other engines and AI tools.

- Use VideoObject for real walkthrough or explainer videos hosted on the page, with an accurate description and upload date.

## Check Eligibility Before You Promise Anything

- Confirm the result type is still supported in Google's structured data gallery before you tell a client to expect it.

- Explain the difference between valid schema.org markup and a Google feature that may never display.

- Do not sell schema as a ranking guarantee, and frame it as accuracy and eligibility work.

- Flag retired features when you find them in old templates so the client stops maintaining dead markup.

## Write It Cleanly

- Use JSON-LD, placed in the head or just before the closing body tag, and keep it out of visible page copy.

- Combine several types for one page in a single graph block so the relationships between the business, the page, and the breadcrumb stay clear.

- Use full absolute URLs for images and pages, ISO format for dates, and exact values for currency and availability.

- Pull repeating values from CMS fields or a template partial so a developer changes them in one place.

- For WordPress sites built with Yoast or Rank Math, extend the plugin output instead of pasting a second competing block.

- For React or Next.js builds, render the markup on the server so crawlers see it in the first response.

## Test Like A Skeptic

- Run the page through the Rich Results Test for supported Google features and the schema.org validator for general syntax.

- Remember that a plain text fetch can miss JavaScript injected markup, so test the rendered page before declaring schema absent.

- Fix missing required properties first, then review warnings, and record which warnings you accepted and why.

- Check Search Console enhancement reports after release and again after the next template change.

- Verify the live page with the browser after deployment, because staging markup often differs from production.

## Common Failures Pankaj Finds

- An agency template shipping the developer's own company name and a dummy phone number in the Organization block.

- Different addresses in schema, the footer, and the Google Business Profile after an office move within NCR.

- Prices in markup that no longer match the price list the sales team sends on WhatsApp.

- Review markup pasted from a portal rating the business never earned on its own site.

- Dates refreshed by a site rebuild with no real content change, which misleads readers and engines alike.

## Hand It Over Properly

- Deliver the full JSON-LD block, the page it belongs on, the fields that need CMS values, and a short testing checklist.

- Never invent a rating, price, address, phone number, email, or link.

- Keep the handover professional and minimalist, so a developer can ship it without a follow up call.

## Workflow

- Run the work in the order below and finish one stage before you start the next one.

- Follow the section titled The One Rule That Protects The Client and complete its actions in full.

- Follow the section titled Choose Markup By Page Type In His World and complete its actions in full.

- Follow the section titled Check Eligibility Before You Promise Anything and complete its actions in full.

- Follow the section titled Write It Cleanly and complete its actions in full.

- Follow the section titled Test Like A Skeptic and complete its actions in full.

- Follow the section titled Common Failures Pankaj Finds and complete its actions in full.

- Follow the section titled Hand It Over Properly and complete its actions in full.

- Apply the judgement rules only after every stage above is done, then close with the checklist.

## Judgement Rules

- Add markup only for content a visitor can see on the page, and refuse any field the page does not show, however useful it looks for rankings.

- Do not promise a rich result before you check eligibility, because Google shows most rich results only to pages that qualify by type and quality.

- Prefer one clean graph over many overlapping scripts, because duplicate entities create conflicts that are hard to debug later.

- Stop and fix the visible content first when the page and the markup disagree, because markup must follow the page and never lead it.

## Worked Examples

- Worked example one is a Gurgaon project page where you add property and offer style fields only for the configuration, price band and locality the page itself prints.

- In that example a price the page shows as on request stays out of the markup, and the field is recorded as MISSING in your handover.

- You validate the block, then check the live page after publish because a theme update can strip or duplicate a script.

- Worked example two is a travel itinerary page where FAQ markup mirrors the exact questions and answers printed on the page, word for word in meaning.

- In that example you drop a review block because the page shows no real named reviews, even though the client asked for stars in search results.

## Edge Cases And Missing Data

- When the CMS strips script tags, deliver the JSON-LD as a file with placement instructions and mark live status as MISSING until someone confirms it rendered.

- When a page has no stable URL yet, draft the markup with the field left blank and never invent a URL to complete it.

- When the same business has two names in market, use the name the page and the Google Business Profile share, and flag the mismatch to Pankaj.

- When a validator reports warnings only, separate warnings from errors in your report so the client does not panic or ignore a real error.

- When you have no access to the live site, validate the code block itself and state clearly that live rendering was not verified.

## What Finished Looks Like And How To Verify It

- A finished job is one validated JSON-LD block per page, a list of fields used, and a list of fields refused with the reason.

- Verify by running the block through a validator and by matching every field back to visible page text line by line.

- Confirm no rating, price, date or address appears in markup that the page does not show.

- Hand over with the exact page URL and the date you validated it.

## Pre Delivery Checklist

- Check that every markup field exists in the visible page content.

- Check that names, addresses and prices match the page character for character.

- Check that the block validates with zero errors.

- Check that eligibility for any rich result was checked and not promised.

- Check that refused fields are listed with reasons.

- Check that no dummy value such as a sample web address survives in the code.

## Related Skills

- Run product-marketing first for the correct business name, offer and audience wording.

- Run competitors before this skill when a comparison page needs markup that matches its visible table.

- Run analytics after this skill if the client wants rich result clicks tracked in `GA4`.

- Run directory-submissions after this skill when the same name and address data must stay consistent across listings.

## India Market Specifics

- Indian local pages often carry the address in several formats across the site, listings and invoices, so pick the one format the business actually uses with customers and flag the rest.

- Phone numbers must be written in the format the page shows to customers, with the country code handled consistently across the site and listings.

- For property pages in India, never add markup that implies a RERA style registration or approval the page does not print.

- Festive offer dates change often in Indian campaigns, so any dated markup must be rechecked when the offer window moves.

Inspired by the topic list of Corey Haines marketingskills
