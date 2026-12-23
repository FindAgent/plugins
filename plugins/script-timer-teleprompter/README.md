# Script Timer & Teleprompter

Estimate your script's read time per section against a target, then read it on an in-chat teleprompter at that same adjustable pace.

## What it does

Script Timer & Teleprompter times a script before you rehearse it. Give it the script text, its language and a pace: one of two published reading-aloud rates (Trauzettel-Klosinski & Dietz 2012, IReST; Brysbaert 2019) or your own words per minute. It returns an estimated read time for each section and for the whole script, the seconds over or under a target with the number of words to cut or add in each section, long sentences and breath points for a limit you choose, and an in-chat teleprompter that scrolls at the pace used for the estimate, which you can slow down or speed up. Times are estimates from a word count and a stated words-per-minute pace; real delivery varies by speaker and language. Published paces measure reading aloud, not presenting, and the source is shown with every result. It does not change your wording, record audio or video, or listen to your voice, and it gives no advice on what the script says. Languages written without spaces between words are not supported. Results are written in English. The teleprompter appears in chat apps that show app panels; elsewhere you get the timing as text. Long scripts take longer, because your assistant sends the whole text w…

Script Timer & Teleprompter is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Skills it offers

- **open_form**: Opens the input form for run_full: the script, its language, the pace basis and the optional target, breath limit and teleprompter settings.
- **run_form**: Internal: called when the user submits the form opened by open_form.
- **run_full**: Times a script end to end: a read-aloud estimate per section at a stated pace (a published rate or the user's own words per minute), an optional word budget ag…
- **list_capabilities**: Lists the five things this agent does (estimate the read time, split into sections, fit to a target, mark breath points, open the teleprompter) and what it doe…
- **plan_inputs**: Returns the form for one tool of this agent: its questions, schema and an example with every value null.
- **discover_intent**: Maps the task the user picked to the tool that does it.
- **estimate_read_time**: Estimates the read-aloud time of each section and of the whole script at a stated pace: a published rate for the language (irest_2012 or brysbaert_2019) or the…
- **split_sections**: Shows how the script is split into sections (by lines that start with #, or by paragraph), with the words and pause N seconds of each, before any timing.
- **fit_to_target**: Compares the estimated read time with target_seconds and says how many seconds over or under it is and how many words to cut or add in each section, sparing th…
- **mark_pauses**: Lists the sentences longer than max_phrase_seconds at the stated pace, the long phrases with no comma or other pause point, and breath points at existing pause…
- **open_teleprompter**: Opens the script in an in-chat teleprompter panel that scrolls at the pace used for the estimate; the user can change the pace, text size and mirroring there.
- **get_flow_status**: Not for the model or the panel.

## Try asking

- Here is my talk in English. Estimate the read-aloud time for each section using the Brysbaert 2019 rate.
- My script has to fit 90 seconds at 150 words per minute. How many words should come out of each section?
- At 140 words per minute, where should I breathe if I never want to speak longer than 8 seconds without a pause?
- Open this script in the teleprompter at 140 words per minute, mirrored.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Script Timer & Teleprompter.

From FindAgent: https://findagent.cloud/agents/script-timer-teleprompter

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/script-timer-teleprompter

Reviewed by FindAgent on 2026-12-23.

This plugin connects to the agent hosted on FindAgent; its parts run there.
