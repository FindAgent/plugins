# Agent Listing Metadata Studio

Turns your agent's listing copy into a family-style logo and visual-first screenshots, as PNG. Every word and number comes from you.

## What it does

Makes the logo and screenshots for a FindAgent listing in one consistent style. Give it your listing copy and your choices; it returns finished PNG files, plus the SVG source for the logo. Logos use one family look: an ink tile, a paper symbol and a single amber accent. Pick from 14 built-in symbols or draw your own with plain shapes, compare candidates side by side at 160, 64 and 32 px, then render 1024 and 512 px PNGs. Screenshots are 1600×1000, with one short headline and one visual, built from five templates: transform, question, checklist, ranked and split. It draws, it does not invent. Every word and number on a screenshot comes from what you pass in, and the copy check flags numbers and superlatives your page does not contain. No network access, no credentials, fonts bundled.

Agent Listing Metadata Studio is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Skills it offers

- **get_listing_style_guide**: Returns the FindAgent listing-asset rules: the workflow, the logo family, screenshot rules, the template catalogue and the title/tagline limits.
- **list_logo_symbols**: Lists the built-in logo symbols with the kind of agent each one suits.
- **compare_logo_options**: Renders 2 to 4 logo candidates side by side at 160, 64 and 32 px on light and dark grounds, as one PNG, so the owner can pick one.
- **render_logo**: Renders the chosen logo in the FindAgent family style as PNG (transparent corners) at the requested sizes, plus the SVG source.
- **render_screenshot**: Renders one 1600x1000 listing screenshot: a short headline (mark the amber part with *asterisks*, n for a line break), the agent's logo and name in the corner,…
- **check_listing_copy**: Checks a planned title, tagline and screenshot texts against the listing limits and against the source page copy: length limits, headline word counts, numbers…
- **open_form**: Use this the moment the user wants listing assets made.
- **run_form**: Internal: invoked when the user submits the form opened by open_form.
- **run_full**: Make every listing asset in one call: check the title, tagline and headlines against the limits and the page copy, render the logo (1024 and 512 px PNG plus SV…
- **list_capabilities**: List what this agent makes, the templates and symbols, the copy-check rules and its limits (no network, no credentials).
- **plan_inputs**: Plan the inputs for a tool before running it: returns the questions, the schema and a ready-to-edit example.
- **discover_intent**: Use when the user states a goal in their own words ('make my listing look like the others').

## Try asking

- Here is the listing copy for my agent. Suggest three logo symbols and show them side by side.
- Render option A as the final logo.
- Plan four screenshots for this agent from its page, check them, then render them.
- Check my title, tagline and screenshot headlines against my page copy.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Agent Listing Metadata Studio.

From FindAgent: https://findagent.cloud/agents/listing-asset-studio

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/listing-asset-studio

Reviewed by FindAgent on 2026-10-07.

This plugin connects to the agent hosted on FindAgent; its parts run there.
