# YC Pitch Deck Agent

Turns startup facts into a YC-style 10-slide deck spec and review; the PPTX is built by your client's PPTX skill. Never invents numbers.

## What it does

The YC Pitch Deck Agent interviews a founder for missing facts and prepares a Y Combinator-style application deck: 10 main slides plus appendix, as a structured deck_spec.json and a short review.md. It follows Seibel's six points, the Aaron Harris slide order and Kevin Hale's design rules (large type, one idea per slide, no decoration). Seven prompt-based tools guide the pipeline: intake validation, slide-order planning, deck-spec building, a 15-rule linter (no invented numbers, a real milestone in the Ask, bottom-up market math, honest competitors, consistent figures), review writing, an optional Demo Day cut and a fact-check plan for time-sensitive YC facts. What it does not do: the tools return text and JSON only. The .pptx file is built by your own client (for example Claude with a PPTX skill or code execution), the web searches for deadlines and the standard deal are run by your client, and the lint gate is a rule the agent follows, not code that blocks it. If your client cannot build PPTX files, you still get the JSON spec and the review. Built for founders at any stage up to seed applying to Y Combinator. Not a financial model, legal advice or fundraising strategy tool.

YC Pitch Deck Agent is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Tools it offers

- **validate_founder_input**: Checks a partial or complete FounderInput object for missing, contradictory or weak fields and returns the next interview questions (max 4, priority-ordered).
- **plan_slide_order**: Decides whether traction is strong and returns the final main-slide order (title first, ask last, team or traction at position 2) with the reason.
- **build_deck_spec**: Builds the DeckSpec JSON (9-10 main slides plus appendix) from a complete FounderInput and a slide order.
- **lint_deck_spec**: Runs lint rules L01-L15 on a DeckSpec and returns findings (rule, severity block|warn|info, message, fix), a per-rule checks list and a numbers_checked list so…
- **write_review**: Writes the review.md text: what is strong, block and warn findings with fixes, an Unverified section listing every YC fact the client could not confirm, the fo…
- **demo_day_cut**: Optional: turns a lint-clean DeckSpec (9-10 main slides) into a 6-slide, roughly 60-second Demo Day cut (definition and hook, progress, why now and market, tea…
- **yc_fact_check_plan**: Returns the web-search checklist for time-sensitive YC facts (deadline, batch dates, deck field, standard deal) and any market statistic.

## Try asking

- Build a YC application deck for my startup. Here are my notes and our current traction numbers.
- Audit my existing pitch deck against YC's format and tell me which slides are weak and how to fix them.
- We have no paying customers yet. Help me build an honest YC deck from what we did in the last two months.
- Rebuild my deck with updated traction: 120 weekly active users, up 25% per week over 6 weeks.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use YC Pitch Deck Agent.

From FindAgent: https://findagent.cloud/agents/yc-pitch-deck-agent

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/yc-pitch-deck-agent

Reviewed by FindAgent on 2026-10-30.

This plugin connects to the agent hosted on FindAgent; its parts run there.
