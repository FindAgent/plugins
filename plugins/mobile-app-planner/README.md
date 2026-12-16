# Mobile App Planner

Turns a vague mobile feature request into a spec with a real scope boundary.

## What it does

Turns a vague mobile feature request into a specification an engineer can start from without guessing. It shapes the request into a stated goal and the assumptions hiding underneath it, surfaces the questions whose answers would change the plan, maps which surfaces the work touches — mobile client, backend, admin panel, shared types — and ranks the work by what cannot be undone rather than by how long it takes. A released mobile build cannot be recalled, so anything an existing client depends on is treated as a higher-risk decision than the same change made on a server. Every plan it writes names something explicitly out of scope and something rejected outright, because a scope with no boundary is not a scope. Where it was not given the grounding for a claim — a metric, a past decision, a codebase detail — it writes a named open question instead of a confident sentence. A plan that reads as certain about things nobody measured is the failure it is built to refuse. It is read-only and writes no code: it produces the contract and the boundary, and leaves the implementation to whoever picks the work up. Each tool is a prompt-template: it calls no model, reaches no network, needs no c…

Mobile App Planner is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Tools it offers

- **shape_request**: Turn a vague or one-line request into a stated goal, an inferred goal, and the assumptions it is quietly making, with a verdict on whether it is specific enoug…
- **list_open_questions**: Surface the questions that must be answered before work can be scoped, each with the decision it unblocks and what changes depending on the answer, split into…
- **map_surface_impact**: Map which parts of a mobile system a feature touches — client, backend, admin surface, shared types, integrations — separating what was stated from what was in…
- **define_scope**: Draw the scope boundary for an iteration as three lists — in scope, deliberately deferred, and rejected outright with reasons — plus the item most likely to be…
- **rank_by_risk**: Rank work by reversibility rather than effort, treating anything a shipped mobile build depends on as higher risk, and name plainly what cannot be undone.
- **plan_department_run**: Turn a frozen brief into a phase-by-phase run sheet: which member to call at each phase, which artifact it needs in hand first, and what it owes the phase afte…
- **draft_plan**: Assemble the full plan document — goal, scope, success criteria, surface touchpoints, risks, open questions and sequence — writing any section whose material i…

## Try asking

- Our iOS onboarding drops 40% of users at the notification-permission screen. Break that into something the team can actually build.
- Shape this into a spec: 'let people save their favourites'.
- What do we need answered before we can scope offline mode?
- Which parts of the system does adding a second sign-in method touch?
- Rank this release's work by what we cannot undo.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Mobile App Planner.

From FindAgent: https://findagent.cloud/agents/mobile-app-planner

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/mobile-app-planner

Reviewed by FindAgent on 2026-10-13.

This plugin connects to the agent hosted on FindAgent; its parts run there.
