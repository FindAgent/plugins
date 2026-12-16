# PDF Concept Map Agent

Paste text from up to 10 PDFs and get a concept map for analysts and students, with every link quoted or marked inferred.

## What it does

Give the agent the text of up to 10 documents (60,000 characters in total) and get a concept map: the people, organizations, products and ideas they mention and how they connect. The agent takes document text, not PDF files: ask Claude to read your PDF and pass its text, keeping page breaks as page N lines. Scanned PDFs with no text layer cannot be read directly; ask Claude to transcribe the pages first. Negation is checked in English and Turkish only, with a fixed word list (such as not, never, cannot and refuses); other ways of denying something may pass as affirmed, Turkish negation by verb suffix (such as "-maz", "-medi") is not checked by the word list, and scripts without spaces between words, such as Japanese or Chinese, are not supported. Your own model proposes the links; the server then checks them as far as text can show. A link marked stated carries a quote that the server found word for word in the cited sentence, with the document and page. The wording of each relation is the model's; only the quote and the concept names are checked. A link marked inferred lists the 2 to 5 sentences it rests on; it is checked only for the concept names and the sentence ids, and the m…

PDF Concept Map Agent is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Skills it offers

- **open_form**: Use this when the user wants a concept map of their documents but has not given the text yet.
- **run_form**: Internal: invoked when the user submits the form opened by open_form.
- **run_full**: Use this whenever the user pastes document text (in English or Turkish) and wants a concept map; answer from the verified map, not from your own reading.
- **build_concept_map**: Use this whenever the user pastes document text (in English or Turkish) and asks what it says or how things in it connect; answer from the verified map, not fr…
- **connect_concepts**: Use this whenever the user asks how two people, companies or topics in their documents (in English or Turkish) are connected; answer from this sourced path, no…
- **explain_concept**: Use this whenever the user asks what their documents (in English or Turkish) say about one person, company or topic; answer from these quoted links, not from y…
- **map_overview**: Use this whenever the user wants to review a map already built: central concepts, groups, bridges, contradictions between documents, coverage per document and…
- **list_capabilities**: List what this agent does, its five agent tools, its limits and what it never does.
- **plan_inputs**: Plan the inputs for a tool before running it: returns the questions and the schema, with no invented example.
- **discover_intent**: Use this whenever the user's goal with their documents is unclear: it maps the intent they pick (build, connect, explain or overview) to the tool that serves i…
- **get_flow_status**: Panel-only status probe: the result panel asks it for the step card of the last call.

## Try asking

- Map these three documents and show me how the main companies connect, with the sentence behind each link.
- How is Acme connected to the new pricing policy across my notes?
- Explain everything these papers say about 'transfer learning', with quotes.
- Which statements in these documents contradict each other?

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use PDF Concept Map Agent.

From FindAgent: https://findagent.cloud/agents/pdf-concept-map-agent

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/pdf-concept-map-agent

Reviewed by FindAgent on 2026-11-14.

This plugin connects to the agent hosted on FindAgent; its parts run there.
