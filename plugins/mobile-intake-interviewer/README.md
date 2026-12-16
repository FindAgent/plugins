# Mobile Intake Interviewer

Runs the intake interview one question at a time and freezes the brief.

## What it does

Runs the intake interview for a mobile feature request: asks one question at a time, scores each answer for whether it actually decided anything, and refuses to call the brief ready until the open decisions are closed. It exists because a department that produces a question LIST leaves the interview itself to whoever is calling it — four questions or sixteen, with nothing to say which was right. This asks the next question, one at a time, carrying the reason it is being asked and what changes depending on the answer, and it scores the reply by what the reply commits to rather than by matching it against a list of phrases. It then freezes the brief. A frozen brief carries the answers, the questions that were never answered, and every assumption standing in for one — so the work that follows is done against a boundary somebody agreed to rather than against gaps that were quietly filled in. It holds nothing between calls and says so. The brief travels as an argument, because a handle to storage that does not exist is worse than no handle at all. It never talks to the end user: it hands the caller a question to ask, and a caller who answers on the user's behalf has broken the only rul…

Mobile Intake Interviewer is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Tools it offers

- **discover_intent**: Classify an incoming request, name the department route it takes, the first tool to call, and which members bear on it — so the order of work is read rather th…
- **list_capabilities**: List the department's members and what each one owes the others, filtered to the task in hand, so the roster is readable without calling every member to find o…
- **open_brief**: Open an intake brief from a raw request: the brief skeleton, the decisions that must be closed before anyone builds, and the order to close them in.
- **ask_next_question**: Given the brief so far, produce the single next question to put to the requester, with the decision it closes and what changes either way — one question, not a…
- **record_answer**: Record an answer into the brief and score whether it actually closed the decision, judging what the answer commits to rather than matching it against a list of…
- **assess_readiness**: Score how ready a brief is to hand to design and build, against a stated threshold, and name what is still blocking it — refusing to inflate the score to end t…
- **freeze_brief**: Freeze a brief for handoff: the full agreed text, every question that was never answered, and every assumption standing in for one, marked as assumptions.
- **check_phase_gate**: Check whether the artifact the next phase requires was actually supplied, and refuse the handoff by name when it was not, instead of letting the phase start on…

## Try asking

- Start a brief: our onboarding loses 40% of users at the notification-permission screen.
- Here is the brief so far — what should I ask next?
- The answer was 'React Native, and only for the celebration modal'. Record it and score it.
- Is this brief ready to hand to design, or what is still blocking it?
- Freeze this brief and list every assumption we are carrying into build.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Mobile Intake Interviewer.

From FindAgent: https://findagent.cloud/agents/mobile-intake-interviewer

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/mobile-intake-interviewer

Reviewed by FindAgent on 2026-10-13.

This plugin connects to the agent hosted on FindAgent; its parts run there.
