# Mobile Feature Developer

The file-level plan you approve before anyone opens an editor.

## What it does

Brings implementation discipline to a mobile feature before any file is opened — the part that decides whether a change is clean or becomes next quarter's cleanup. It produces the file-level plan first: every file to create, every file to modify and what changes in it, every file deliberately left alone, and every new dependency — as something to approve before editing starts, not a summary written afterwards. A plan that can be rejected in thirty seconds is worth more than a diff reviewed in an hour. It is built around reuse and convention. Before proposing new code it asks what already exists that does this, because the most expensive line in a codebase is the second implementation of something it already had. It works from the conventions it is given rather than from habit, and where it was given none it says the plan follows generic practice and must be reconciled with the real codebase — instead of quietly importing another project's style. It also holds the line on the operations that should never be casual: deploys, releases, pushes to protected branches, dependency additions, and anything touching payments or subscription state. Those get named and stopped, not performed.…

Mobile Feature Developer is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Tools it offers

- **check_repo_conventions**: List what to establish about a codebase before writing in it — structure, naming, error handling, existing utilities — as questions to answer from the code rat…
- **plan_file_changes**: Produce the file-level plan to approve before editing — files created, files modified and how, files deliberately untouched, and new dependencies with their ju…
- **plan_implementation**: Order the work so the risky and irreversible parts land first, each step ending somewhere verifiable rather than half-finished.
- **check_change_guardrails**: Check a proposed change against the operations that must never be casual — deploys, protected branches, payment and subscription logic, secrets, dependency add…
- **plan_verification**: List what to run and look at before calling a change done — type checks, lint, tests, and the manual paths automated checks cannot reach on a mobile client.
- **check_rollout_mechanics**: Check the release mechanics of anything gated on a date, a flag or a remote value — device clock, time zone, kill-switch, store timeline, what is baked into th…
- **draft_handoff_report**: Write the handoff for review and QA — what changed, how to verify it, what is deliberately not covered, and which checks were actually run versus merely listed.

## Try asking

- Here's the design spec for the saved-items screen. Give me the file-level plan before we start.
- What should I read in this repo before implementing a new API handler?
- Break this feature into an implementation order that puts the risky part first.
- This change adds two npm packages — talk me through whether they're worth it.
- Write the handoff notes for QA: what changed and how to verify it.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Mobile Feature Developer.

From FindAgent: https://findagent.cloud/agents/mobile-feature-developer

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/mobile-feature-developer

Reviewed by FindAgent on 2026-10-13.

This plugin connects to the agent hosted on FindAgent; its parts run there.
