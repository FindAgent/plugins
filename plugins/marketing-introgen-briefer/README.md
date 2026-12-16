# Marketing Motion Video Briefer — IntroGen

Turns approved ad creative into an IntroGen motion-graphics brief. Every claim checked, one production per approval.

## What it does

Briefer is the bridge between a video-ad creative pipeline and IntroGen, a Remotion-based programmatic motion-graphics studio. It reads the upstream creative output - the campaign brief, the scored angle map, the hook bank, the script pack, the production plan - and translates it into the only thing IntroGen actually accepts: a brand URL, a video type, and producer direction. The translation is the point. IntroGen is not a generative video model: you cannot hand it shot beats, continuity kits or per-second timing, and every claim in the film must trace back to a fact on the brand's own site or the studio's fact-gate rejects it. Briefer maps angle families to the right video type, folds banned elements, do-not-say lists and compliance constraints into a single avoid list, classifies each claim as safe, direction-only or droppable, and declares plainly which upstream decisions cannot cross the boundary. It is deliberately conservative at the gate. It shows the complete mapping before anything is triggered, plans one production per approval, answers the studio's blocking questions only from the pipeline documents, and plans a half-resolution preview before any full render. It is hone…

Marketing Motion Video Briefer — IntroGen is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Tools it offers

- **read_pipeline_output**: Read the upstream creative pipeline output and report what is present, what is missing, and which decisions the brief cannot yet be built without.
- **check_studio_constraints**: Turn the studio's current state into a go or no-go list before briefing, so a known broken capability is surfaced up front instead of discovered mid-production.
- **map_pipeline_to_introgen**: Choose the IntroGen video type for the approved angle and translate the pipeline documents into the studio's option surface field by field, declaring what cann…
- **build_avoid_list**: Fold banned elements, do-not-say entries, do-not-reference competitors and compliance constraints into the single avoid field that carries the pipeline's compl…
- **classify_claims_for_fact_gate**: Classify every claim the film would make as supported by the brand site, usable only as tonal direction, or unpublishable, so nothing fabricated reaches a rend…
- **write_producer_notes**: Turn hook language and angle intent into a compact producer direction paragraph, since IntroGen accepts direction rather than shots or a script.
- **plan_variants**: Plan how approved hooks and lengths become real outputs on a studio where each variant is its own production run, not a cheap recombination.
- **draft_briefing_record**: Assemble the auditable briefing record that captures what was sent to the studio, what was dropped, and why, as the handoff back to the test stage.

## Try asking

- Here is the campaign brief and angle map from our last marketing run - build the IntroGen brief for the top-ranked angle and show me the mapping before anything is triggered.
- Which of these angles can actually be produced on IntroGen, and which can't?
- Our angle is objection-handling for a mobile app, vertical, 30 seconds, Turkish copy. Which IntroGen video type fits and what would the opts object look like?
- Here is the studio state - is media generation on, is the music library usable, and did the last render succeed?
- Write the briefing record for the production we just approved.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Marketing Motion Video Briefer — IntroGen.

From FindAgent: https://findagent.cloud/agents/marketing-introgen-briefer

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/marketing-introgen-briefer

Reviewed by FindAgent on 2026-10-07.

This plugin connects to the agent hosted on FindAgent; its parts run there.
