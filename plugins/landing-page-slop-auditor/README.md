# Landing Page Slop Auditor

Paste page HTML, get 9 AI-slop UI checks with rule ID, line and reason for founders and agencies. No invented findings.

## What it does

Landing Page Slop Auditor checks the HTML you paste (and an optional style sheet) for nine patterns that make AI-built pages look generic: overused default fonts, purple-blue gradients, cards inside cards, glass cards, skipped heading levels, images without alt text, text under 12px, low contrast and leftover filler Latin text. Every finding carries its rule id, line, selector, quoted evidence and the reason it matters, sorted by priority with a fix order. Checks that cannot run on a block (a gradient behind text, a CSS variable, an unsupported unit) are listed with the reason instead of being counted as clean. There is no score. If you attach a screenshot, and only when the server has state signing configured, your own assistant writes up to ten short notes that are shown as labeled judgments, never as rule findings. Compare two versions to see which findings were fixed, introduced or unchanged. Mark your brand font as allowed, or set a rule aside with a written reason that stays visible. The agent makes no network call and stores nothing; a page address is only a label. E-mail addresses, phone numbers and key-like values in quoted text are masked; personal names are not detected…

Landing Page Slop Auditor is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Skills it offers

- **open_form**: Use this the moment the user wants a page audited for AI-slop UI patterns and has not pasted the source yet.
- **run_form**: Internal: invoked when the user submits the form opened by open_form.
- **run_full**: Run the whole audit end to end for one pasted page, the same as audit_page.
- **audit_page**: Audit ONE page's pasted HTML (and optional CSS) for nine AI-slop UI patterns: fonts, purple-blue gradients, nested and glass cards, heading skips, missing alt,…
- **compare_pages**: Compare two versions of a page (html_before and html_after, optional CSS for each) with the same nine rules and sort the findings into fixed, introduced and un…
- **list_capabilities**: List the nine rules with their severity and what each measures, the input limits, the refusal codes and what this agent does not do.
- **plan_inputs**: Plan the inputs for a tool before running it: returns the questions, the schema and an editable example with empty values.
- **discover_intent**: Use when the user states a goal in their own words (why does my landing page look generic).
- **get_flow_status**: Panel-only status probe: the result panel asks it where the last audit stands.

## Try asking

- Audit this page's HTML for AI design tells.
- I attached a screenshot of my landing page; what looks generic?
- Compare my page before and after the redesign.
- Check this page; our brand font is Inter on purpose.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Landing Page Slop Auditor.

From FindAgent: https://findagent.cloud/agents/landing-page-slop-auditor

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/landing-page-slop-auditor

Reviewed by FindAgent on 2026-11-08.

This plugin connects to the agent hosted on FindAgent; its parts run there.
