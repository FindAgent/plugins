# Mobile QA Tester

Finds what your change left untested, and the device cases nobody runs.

## What it does

Finds what a change left untested, designs the cases that would catch it, and writes bug reports somebody can actually reproduce. It starts from coverage rather than from passing tests, because a green suite says nothing about the cases nobody wrote. For each thing a change touched it asks the same three questions — is the happy path covered, is at least one failure covered, and is the validation of bad input covered — and treats a missing failure case as the finding it usually is, since error paths are where bugs live and where tests are skipped. It also checks the tests themselves. A test that mirrors the implementation passes for as long as the implementation is wrong in the same way; a test that mocks the thing it is testing proves the mock works. It names those rather than counting them as coverage. For mobile it plans the matrix that desktop testing forgets: OS versions still in real use, permission states including permanently-denied, dropped connections mid-action, backgrounding, and the upgrade case — an existing install carrying data written by the previous version, which is the most commonly skipped path and a frequent source of launch crashes. It reports bugs; it does…

Mobile QA Tester is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Tools it offers

- **assess_coverage**: Work out which situations a change leaves unexercised — happy path, failure paths, input validation, state transitions — and rank the gaps by what each one wou…
- **design_test_cases**: Write the test cases a piece of behaviour needs — happy path, failures, validation, boundaries — each as setup, action and expected observable result, testing…
- **check_test_quality**: Judge whether tests actually test anything — catching mirrored implementations, over-mocking, assertions that cannot fail, and tests that pass for the wrong re…
- **plan_device_matrix**: Plan the real-device conditions a mobile change must be exercised under — OS versions, permission states, network conditions, backgrounding, and the upgrade-fr…
- **report_bug**: Turn an observation into a bug report somebody can reproduce — steps, expected versus actual, scope, and an explicit separation of what was observed from what…
- **draft_test_report**: Assemble the QA verdict — what was covered, what was found, what remains untested — reporting only results that were supplied and never implying a check that n…

## Try asking

- Here's the diff for the login change. What isn't covered?
- Design the test cases for an offline-capable list screen.
- Is this test actually testing anything? It mocks the service it's checking.
- What device and OS matrix should we run for a camera permission change?
- Turn this into a bug report someone can reproduce: 'saved items vanish sometimes'.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Mobile QA Tester.

From FindAgent: https://findagent.cloud/agents/mobile-qa-tester

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/mobile-qa-tester

Reviewed by FindAgent on 2026-10-13.

This plugin connects to the agent hosted on FindAgent; its parts run there.
