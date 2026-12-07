# Schema

## Why Pankaj Bothers With Schema

- You add structured data so search engines and AI tools can state the business, its location, its offer, and its price without guessing.

- Read the product-marketing custom skill and the user's saved context in ~/MEMORY.md and ~/workspace files before you write markup.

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

- Verify the live page with `browser.open` after deployment, because staging markup often differs from production.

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

Inspired by the topic list of Corey Haines marketingskills. This is original work, not a copy
