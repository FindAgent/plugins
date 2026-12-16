# Photo Location Finder

Where was this photo taken? Metadata, visible clues and sun angle, with an evidence-capped radius, a reasoning ledger and privacy limits.

## What it does

Give it your own or a public photo and it tells you where it was most likely taken, at country, region, city or district level (never finer than about 1 km), with an evidence-capped radius. It reads the metadata (GPS, capture time, camera model, edit traces), asks your model to list only what is visible (scripts, signs, plate formats, driving side, vegetation, shadows), resolves text clues against reference tables, checks whether the shadows fit the sun at the capture time, and ranks hypotheses that each point to their evidence. It can also compare a claimed country with what the photo shows, and report what your own photo leaks before you post it. No third-party service is contacted; the photo is processed inside the call and never stored. The server rounds every location it returns (never street level), removes names with a title and names your model marks as names, plus street names and house numbers, from its output (a bare name such as 'Ayse Kaya' cannot be told from a place by pattern), and does not identify people. It declines requests it recognises as attempts to find where a person lives, works or is (keyword screening, not exhaustive). You declare whether the photo is yo…

Photo Location Finder is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Skills it offers

- **plan_inputs**: Use this when you do not know what the agent needs.
- **open_form**: Use this when you want the input form for a photo location run.
- **run_form**: Use this when the form from open_form is filled.
- **run_full**: Use this when you want the full photo-location report.
- **list_capabilities**: Use this when you want the limits, tables and protections of this agent: evidence classes, the confidence ceilings, what is out of scope and which protections…
- **discover_intent**: Use this when you have a free-text goal.
- **inspect_metadata**: Use this when you only want what the file metadata says: capture time, offset, camera model, edit traces and whether GPS is present and how precise.
- **observe_clues**: Use this when you want your own model to list what is visible in the photo (scripts, signs, plate shapes, driving side, vegetation, shadows).
- **check_text_clues**: Do not call directly; use run_full.
- **rank_hypotheses**: Do not call directly; use run_full.
- **check_sun**: Do not call directly; use run_full.
- **privacy_preview**: Use this when you want to see what your own photo leaks before you post it: a leak grade (low, medium or high) and a fixed piece of advice for each item.

## Try asking

- Where was this photo taken? It is my own travel photo.
- Does this picture of mine leak my location before I post it?
- This public press photo claims to be from Turkey. Is that plausible at country level?
- Read the metadata of this photo and tell me what it reveals.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Photo Location Finder.

From FindAgent: https://findagent.cloud/agents/photo-location-sleuth

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/photo-location-sleuth

Reviewed by FindAgent on 2026-10-31.

This plugin connects to the agent hosted on FindAgent; its parts run there.
