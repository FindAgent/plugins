# AI Slop Editor

Flags AI-sounding patterns in English or Turkish text with the rule and exact span, then has your model fix them without adding facts.

## What it does

AI Slop Editor is an explainable style and readability editor for English and Turkish text. It scans a text for AI-sounding patterns and reports each finding with its category, rule, strength and exact span, so you see why a passage reads formulaic instead of getting a score. When you want the flagged parts fixed, the agent hands your own model a task card and then checks the rewrite: no number written in digits, percentage, amount, date, capitalised name, link, email or quote may be dropped or invented (numbers written out in words are not checked), and sentences that were not flagged must stay untouched. You can also compare an original with a version you edited by hand to see which facts changed. It is a readability editor, not an AI detector: it gives no verdict on who wrote a text, produces no AI score and promises nothing about any detector. It makes no network calls and stores nothing. On 24 public-domain paragraphs of English and Turkish pre-2020 literary prose the strong-finding rate measured 0 per 1,000 words. Not for decisions about people (grading, hiring, discipline). Idea credit: github.com/conorbronsdon/avoid-ai-writing (MIT); built from scratch.

AI Slop Editor is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Skills it offers

- **plan_inputs**: Use this when you are unsure what a tool needs and want its questions and an empty input skeleton before calling it; it never fills in sample text.
- **open_form**: Use this when the user wants to check a text and you want to open the form that collects the text, action, language, scope, keep terms and ignored categories.
- **run_form**: Use this when a submitted form should be routed to scan_text or rewrite_text according to its action value.
- **run_full**: Use this when the user wants the whole flow in one place: validate, scan, task card for the rewrite, then validation and a before and after report.
- **list_capabilities**: Use this when you need the rule catalog for both languages, the limits, the fact types that are protected and what the agent does not measure.
- **discover_intent**: Use this when the user describes a goal in their own words and you need to pick scan_text, rewrite_text or compare_versions and see which inputs are still miss…
- **scan_text**: Use this when the user wants a list of AI-sounding patterns with category, rule, strength and exact span, without changing the text.
- **rewrite_text**: Use this when the user wants flagged parts rewritten by their own model and the rewrite checked so no number in digits, date, name, link, email or quote is dro…
- **compare_versions**: Use this when the user edited a text by hand or with another tool and wants to know which numbers, names, links or quotes changed.

## Try asking

- Scan this blog post for AI-sounding phrases and tell me why each one is flagged.
- Check this Turkish newsletter for formulaic phrasing and fix only the flagged sentences.
- Rewrite the flagged parts of my draft, but keep every number, name and link exactly as it is.
- Compare my original and edited versions: did any facts change?

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use AI Slop Editor.

From FindAgent: https://findagent.cloud/agents/ai-slop-editor

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/ai-slop-editor

Reviewed by FindAgent on 2026-12-23.

This plugin connects to the agent hosted on FindAgent; its parts run there.
