# Marketing Video Ad Tester

QA-checks your finished clips and sets up tests that change one thing at a time. No score without a measurement.

## What it does

Runs the three jobs at the end of a video ad pipeline: checking whether a produced clip matches what was specified, structuring the test so its result can actually be read, and reading the result honestly afterwards. It never scores a dimension it has not measured. It writes the exact commands that produce the technical facts and the extracted frames, then judges from what comes back — and where something cannot be judged from frames at all, such as lip-sync or the audio mix, it returns not-reviewed with the reason rather than a plausible number. An invented score passes a clip nobody checked. Its test setup moves ONE variable per cell, because a winner across two differences is a winner nobody can learn from, and it refuses a readout on a test that has not accumulated enough data to be read. A result below readability is not a weak signal; it is noise, and noise acted on is worse than no test. It closes the loop. The readout produces the feedback that goes back to the angle, hook and script stages, so the next cycle starts from a result instead of from guesswork.

Marketing Video Ad Tester is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Tools it offers

- **plan_qa_measurements**: Write the exact measurement commands QA needs for a set of clips, and say which dimensions those measurements can and cannot settle.
- **score_clip**: Apply the six-dimension rubric to measurements somebody else took, from supplied measurements and frames only, returning not-reviewed for anything the material…
- **design_test_matrix**: Structure the test so exactly one variable moves per cell and each cell can reach a readable result inside the budget and window.
- **check_readout_readiness**: Decide whether a test has accumulated enough to be read at all, and refuse the readout when it has not, rather than producing a direction from noise.
- **write_readout**: Read a completed test: what won, what died, what was attributable and what was not, separating a result from a difference that could be chance.
- **draft_feedback_documents**: Turn a readout into the feedback that goes back to the angle, hook and script stages, so the next cycle starts from a result rather than from guesswork.

## Try asking

- Write me the QA measurement commands for these clips.
- Here is the ffprobe output and the frame descriptions — score this clip.
- Set up the test so each cell moves one variable.
- Is there enough data to read this test yet?
- Here are the results — what won, and what goes back to the angle stage?

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Marketing Video Ad Tester.

From FindAgent: https://findagent.cloud/agents/marketing-ad-tester

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/marketing-ad-tester

Reviewed by FindAgent on 2026-10-13.

This plugin connects to the agent hosted on FindAgent; its parts run there.
