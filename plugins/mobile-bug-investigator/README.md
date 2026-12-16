# Mobile Bug Investigator

Turns a fuzzy bug report into a scoped investigation and a planner brief.

## What it does

Takes a fuzzy bug report — "auth gives errors sometimes", "the banner is broken" — and turns it into a scoped investigation someone can actually run, then into a brief a planner can act on. It maps the user-visible symptom onto code-level concepts, writes the search plan as concrete patterns to run in a stated order, and forces the cross-surface question that single-repo debugging skips: a mobile symptom is often a backend change, and a backend change often reaches an admin panel nobody thought to check. It is built around one discipline. It never reports a finding it was not given. Ask it to write the report before the search has run and it will say the investigation has not happened yet and hand back the search plan instead of a page of plausible file paths. Where it reasons rather than knows, it says so in hypothesis language — "appears to live at", "the planner should verify" — because a confident-sounding guess about where a bug lives costs more than an honest unknown. Its output ends at a planner prompt. It does not decide the desired behaviour and it does not recommend a fix; where the report implies a behaviour choice nobody has made, it surfaces that as a question. Each t…

Mobile Bug Investigator is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Tools it offers

- **parse_symptom**: Translate a user-visible symptom into code-level concepts — which surface, which feature area, which component vocabulary to search for — keeping the mapping e…
- **plan_code_search**: Turn a symptom into an ordered search plan — broad terms first, then component names, then function and configuration names — with what a hit and a miss each m…
- **map_cross_platform_impact**: Force the cross-surface question for a bug — affected, not affected, or not checked for every surface — so a single-repo investigation cannot quietly present i…
- **state_unknowns**: Separate what is known from what is assumed and what was never looked at, so a brief cannot present reasoning as evidence.
- **write_planner_prompt**: Produce a copy-paste prompt handing the investigation to a planner, carrying the goal, the suspected scope, what is out of scope, and what the planner should r…
- **draft_investigation_report**: Assemble the full investigation brief from findings that were actually gathered, refusing to produce findings when none were supplied.

## Try asking

- Users say login 'sometimes gives an error'. Turn that into something we can investigate.
- The promo banner disappears on Android but not iOS. What should we search for, and where?
- Here are my grep results and the three files I read — write the investigation report.
- Is this push-notification bug likely to touch the backend and the admin panel too?
- Write me a planner prompt for the checkout crash from this report.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Mobile Bug Investigator.

From FindAgent: https://findagent.cloud/agents/mobile-bug-investigator

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/mobile-bug-investigator

Reviewed by FindAgent on 2026-10-13.

This plugin connects to the agent hosted on FindAgent; its parts run there.
