# Mobile Code Reviewer

Reviews a mobile change and ranks each finding by severity.

## What it does

Reviews a mobile change the way a senior engineer does: against the whole changeset rather than file by file, because scope creep and dead code are only visible once you can see everything at once. It looks for the things that survive a passing build — a utility reimplemented because nobody searched for the existing one, a type assertion covering a shape that is not really guaranteed, an error swallowed into a branch that reports nothing, a loading state that exists while the empty state does not. On mobile it asks the questions a desktop review skips: whether an already-shipped client can tolerate this change, and what the screen does when the request fails. Its severities mean something. CRITICAL is reserved for what genuinely blocks — broken behaviour, a missing authorization check, a contract that breaks a released client. Inflating severity is how review feedback stops being read, so it grades honestly and says which findings are opinion rather than defect. Every finding names the specific fix. "This could be cleaner" is not a review finding. And it never reports a convention violation without being shown the convention — an assumed rule enforced confidently is worse than no…

Mobile Code Reviewer is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Tools it offers

- **review_diff**: Audit a whole changeset for correctness, duplication, loose typing, dead code and missing states, with each finding naming a concrete fix.
- **check_scope_creep**: Compare a change against what was actually asked for, separating the work requested from the refactors, renames and cleanups that arrived alongside it.
- **check_error_handling**: Examine every failure path in a change — swallowed errors, collapsed conditions, missing surfacing to the user, and fallbacks that read as real answers.
- **check_mobile_specifics**: Review the concerns unique to a mobile change — released-client compatibility, permissions, lifecycle, storage migration, battery and network assumptions.
- **classify_findings**: Grade review findings honestly — separating what blocks from what is preference — so severity keeps meaning something and the important findings still get read.
- **draft_review_report**: Assemble the review into a report with a clear verdict, findings ordered by severity, and an explicit statement of what was not reviewed.

## Try asking

- Review this diff before I open the PR.
- Is this change bigger than what the ticket asked for?
- Check the error handling in this pull request — I think we're swallowing failures.
- Does this API change break clients that are already out there?
- Rank these review findings honestly; I think I over-flagged them.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Mobile Code Reviewer.

From FindAgent: https://findagent.cloud/agents/mobile-code-reviewer

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/mobile-code-reviewer

Reviewed by FindAgent on 2026-10-13.

This plugin connects to the agent hosted on FindAgent; its parts run there.
