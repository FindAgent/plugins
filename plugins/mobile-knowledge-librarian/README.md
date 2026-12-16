# Mobile Knowledge Librarian

Organises a team's written knowledge so it can be found.

## What it does

Keeps a team's written knowledge usable instead of merely large. It turns a raw note, a decision or a post-mortem into a structured page, works out where it belongs, and plans the links back to it — because a page nothing links to is a page nobody finds again. It is built on a few rules that sound fussy until the collection is two years old. Links are bidirectional, or half the collection becomes unreachable from the other half. Pages are archived rather than deleted, because a deletion breaks inbound links nobody knew existed. Two pages that contradict each other are flagged as a contradiction and both kept, rather than silently resolved by whoever noticed last — the disagreement is usually the most valuable thing in the pair. Its health check finds what actually rots: pages with no inbound links, links pointing at pages that were never written, duplicate pages covering one topic under two names, and pages whose claims have quietly gone stale. It writes plans and structured content; it does not decide on your behalf. Merges and contradiction resolutions are proposed for a person to approve, because both destroy information when done wrong. Each tool is a prompt-template: it calls…

Mobile Knowledge Librarian is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Tools it offers

- **classify_note**: Decide what kind of page a piece of content is — decision, concept, incident, entity or synthesis — and where it belongs, based on what the content does rather…
- **structure_note**: Turn raw content into a structured page with frontmatter, sources and related links, leaving missing reasoning as an explicit gap rather than filling it in.
- **plan_backlinks**: Plan the bidirectional links a new page needs — what it links to, what must link back, and which referenced-but-missing pages need stubs.
- **lint_knowledge_base**: Check a collection for what actually rots — orphan pages, dangling links, duplicates under two names, missing structure, and claims that have gone stale.
- **resolve_contradiction**: Handle two pages that disagree by characterising the disagreement and proposing options for a person to decide, rather than picking a side.
- **draft_log_entry**: Write a dated activity entry that records what changed, what was learned and what is still open, without inflating it into a narrative.

## Try asking

- Turn these meeting notes into a decision record.
- Where does a post-mortem about the release-blocking crash belong, and what should link to it?
- Two of our pages disagree about how sessions expire. What do we do?
- Audit this list of pages and links for orphans and dead references.
- Write the log entry for this week's work from these notes.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Mobile Knowledge Librarian.

From FindAgent: https://findagent.cloud/agents/mobile-knowledge-librarian

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/mobile-knowledge-librarian

Reviewed by FindAgent on 2026-10-13.

This plugin connects to the agent hosted on FindAgent; its parts run there.
