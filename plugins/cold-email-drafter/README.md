# Cold Email Drafter

Finds local businesses, grounds a 3-email cold outreach draft in a real detail from their site, and gate-checks it before you send.

## What it does

Cold Email Drafter helps you reach local businesses with outreach that is grounded in something real. It finds businesses of one category in one area from OpenStreetMap, then takes the text of a business's own website and extracts concrete details, contact addresses and a few signals without using a model. Your own model drafts a three-email sequence around one real detail, and a model-free gate checks every email: any number, name, quote or claim that does not appear in the site text or in your own sender block is rejected, and so are leftover placeholders, banned phrases, long bodies, extra links, HTML, guessed addresses and hidden instructions planted in the page. A per-country checklist for Turkiye (law 6563, IYS, KVKK), the EU and UK, and the US shows what the agent already handled and what stays with you. Declarations such as 'this recipient is a business' are only applied when returned with the agent's confirmation card; the server cannot tell whether you or your model confirmed it, and they remain your responsibility. It never sends email, never schedules, never reads replies, never touches LinkedIn and stores nothing. It will not draft for private individuals or consumers…

Cold Email Drafter is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Skills it offers

- **plan_inputs**: Use this when you need a tool's questions and an empty input skeleton (sender block first) before calling it; it never invents a business or text.
- **open_form**: Use this when the user wants to find businesses, draft a sequence or check a draft and you want the form that collects sender, area/category or business, site…
- **run_form**: Use this when a submitted form should be routed to find_businesses, draft_sequence or check_draft by its mode.
- **run_full**: Use this when the user wants the whole flow for one business: profile its site, task card for a 3-email draft, model-free gate, compliance checklist and report.
- **list_capabilities**: Use this when you need the category table, supported countries, the gate rule catalog, limits and what the agent does not check.
- **discover_intent**: Use this when the user describes a goal in their own words and you need to pick the right tool and see which inputs are missing; it never sends email.
- **find_businesses**: Use this when the user wants a list of local businesses of one category in one city or district from OpenStreetMap, with website, phone and address where OSM h…
- **profile_business**: Use this when the user wants the concrete details, contacts and signals a business's website text contains, extracted deterministically; the site text is fetch…
- **draft_sequence**: Use this when the user wants a three-email cold outreach sequence drafted by their own model around one real detail from the business's site, then gate-checked…
- **check_draft**: Use this when the user wrote emails by hand and wants the model-free gate and the per-country compliance checklist run on them.
- **check_sender_domain**: Use this when the user wants to know whether their sending domain has SPF, DMARC and MX records (DKIM only with a selector).
- **compliance_checklist**: Use this when the user wants the cold-email compliance checklist for a recipient country (Turkiye, EU/UK, US or generic); a summary, not legal advice.

## Try asking

- Find dental clinics in Camden, London and show which ones list a website and email.
- Draft a three-email sequence to this clinic based on something real from their site; I sell online booking software.
- Check my hand-written cold email against the gate and the Turkiye checklist.
- Does my sending domain have SPF and DMARC?

## Outside services

This agent's declared network allowlist, the hosts its code may contact:

- `dns.google`
- `overpass-api.de`

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Cold Email Drafter.

From FindAgent: https://findagent.cloud/agents/cold-email-drafter

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/cold-email-drafter

Reviewed by FindAgent on 2026-11-01.

This plugin connects to the agent hosted on FindAgent; its parts run there.
