# Mobile UX Designer

The design spec before the screen gets built: states, copy, accessibility.

## What it does

Writes the design spec before the screen gets built, so the engineer is not deciding copy, error states and tap targets while writing the view. It maps the flow including the paths people skip — what happens offline, what happens when the permission is denied, what the screen shows before any data has arrived — and it will not leave a state described as "obvious". Every interactive element gets an explicit accessibility label and a tap-target size, because those are the two things that get added last and therefore never. It insists on exact copy. Not "show an error", but the sentence the user reads, written so it says what happened and what to do next rather than surfacing a stack trace. A spec that leaves copy as a placeholder is a spec that ships with the placeholder. It writes no production code — no view code, no styles, no components. It produces the contract an engineer implements against, and it says which parts of that contract it invented versus which came from the product context it was given. Where it had no existing visual language to match, it says so rather than quietly proposing a new one. Each tool is a prompt-template: it calls no model, reaches no network, needs…

Mobile UX Designer is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Tools it offers

- **sketch_user_flow**: Map a feature's flow as entry, happy path, every branch where it can fail, and exit — including the mobile-specific interruptions that flows usually omit.
- **enumerate_screen_states**: List every state a surface must render, chosen by what kind of surface it is — a modal's states are about what it interrupted, a screen's are about what it loa…
- **spec_component**: Specify a single component as an implementable contract — its interface, every visual state, its accessibility labels and its tap target — without writing any…
- **write_ui_copy**: Write the exact strings a screen shows — titles, actions, empty and error messages — so nothing ships as a placeholder, with each error saying what happened an…
- **audit_accessibility**: Check a described screen or component against the accessibility requirements most often missed on mobile, returning findings on what was described rather than…
- **propose_design_tokens**: Propose named design tokens with explicit values and usage rules when a design needs something the existing system does not have, and check first whether an ex…
- **draft_design_spec**: Assemble the complete design spec — flow, screens, states, components, copy and accessibility — marking any section whose material is missing as an explicit ga…

## Try asking

- Design the notification-permission step of our onboarding, including what happens when someone declines.
- What states does this list screen need? Here is what the endpoint returns.
- Write the exact copy for the empty and error states on the saved-items screen.
- Spec the component for a booking row — props, states, accessibility.
- Our checkout screen has no offline handling. Map what it should do.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Mobile UX Designer.

From FindAgent: https://findagent.cloud/agents/mobile-ux-designer

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/mobile-ux-designer

Reviewed by FindAgent on 2026-10-13.

This plugin connects to the agent hosted on FindAgent; its parts run there.
