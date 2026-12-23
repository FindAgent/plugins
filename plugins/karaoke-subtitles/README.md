# Karaoke Subtitles

Turn an SRT or VTT file into word-by-word karaoke subtitles, watch them play in the chat, and get the ASS file with honest timing labels.

## What it does

Karaoke Subtitles turns the SRT or VTT text you already have into an ASS file in which every word lights up in turn, and plays that result in the chat panel on an empty stage in 9:16 or 16:9. It can also shift and retime a subtitle file, convert between SRT, VTT and ASS while counting everything a conversion drops, and check a file for overlapping, out-of-order, zero-length and empty lines while measuring reading speed and line length. Works on subtitle text only. It never hears your audio, so it cannot tell whether highlights match the speech: word times come either from timestamps inside your file or from an estimate based on line length, and every result says which. It does not embed subtitles into video and does not create subtitles from speech. The preview is drawn in the chat panel, not by a subtitle player, so fonts and positions can differ in your player. Reading speed and line length are measured, not judged against any broadcaster's rules. Your subtitle text is not stored. One call handles a limited amount of subtitle text and refuses longer input instead of cutting it. The agent cannot verify that you may use the text, and it does not ask you to declare it. Personal det…

Karaoke Subtitles is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Skills it offers

- **open_form**: Use this the moment the user wants karaoke subtitles made from an SRT or VTT file.
- **run_form**: Internal: invoked when the user submits the form opened by open_form.
- **run_full**: Build word-by-word karaoke subtitles from SRT or VTT text in one call: the same fields and the same result as build_karaoke.
- **build_karaoke**: Turn SRT or VTT text into an ASS file where each word lights up in turn, with a preview the panel plays.
- **convert_format**: Convert subtitle text between SRT, VTT and ASS.
- **shift_and_scale**: Move every time by offset_ms and/or multiply it by speed_factor or a frame-rate pair (fps_from, fps_to).
- **parse_captions**: Read subtitle text without changing it: format, line count, length, skipped blocks, repeated-line pattern, and whether a karaoke build would use word times fro…
- **check_quality**: Find overlapping, out-of-order, zero-length and empty lines, and measure reading speed and line length.
- **list_capabilities**: List what this agent does, its limits, what it does not check and what it never does.
- **plan_inputs**: Plan the inputs for a tool before running it: returns the questions, the schema and the options for each field.
- **discover_intent**: Map the intent the user picked (provided.intent: karaoke, convert, retime, inspect or check) to the tool that does it and its questions.
- **get_flow_status**: Panel-only status probe: the step card of the last agent tool call this server process handled, or null when there was none yet.

## Try asking

- Turn this SRT into karaoke subtitles for a 9:16 video with the classic preset and show me the preview.
- This auto-generated VTT has word timestamps: use them, remove the repeated lines and give me the ASS file.
- Move every line in this SRT 2 seconds earlier.
- Convert this ASS file to VTT and tell me what gets dropped.
- Does this subtitle file have overlapping lines, and which line is read the fastest?

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Karaoke Subtitles.

From FindAgent: https://findagent.cloud/agents/karaoke-subtitles

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/karaoke-subtitles

Reviewed by FindAgent on 2026-12-23.

This plugin connects to the agent hosted on FindAgent; its parts run there.
