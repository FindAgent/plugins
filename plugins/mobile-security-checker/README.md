# Mobile Security Checker

Checks a mobile change for security defects.

## What it does

Audits a mobile change for the security defects that pass a code review and a green build: a credential committed in a test fixture, a handler that authenticates without authorizing, a token written to an analytics event, a dependency added with a name one letter away from a popular package. It treats a diff as adversarial until shown otherwise, and it is deliberately biased toward flagging. A false positive costs a minute; a missed credential costs a rotation and everything that used it in between. Where it cannot tell a real key from a placeholder, it says so and flags it anyway. It knows the mobile-specific mistakes. Anything shipped inside an app binary is readable by anyone who downloads it, so a secret in client code is not hidden by obfuscation — it is published. It checks where sensitive values are stored on-device, what leaves in logs and third-party SDK calls, whether deep links and redirect handling accept destinations from outside the app, and whether transport security has been weakened for a debugging session and left that way. It reports and never fixes, and it never claims to have scanned anything it was not shown. Each tool is a prompt-template: it calls no model,…

Mobile Security Checker is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Tools it offers

- **scan_for_secrets**: Check a change for credentials committed in code, tests, fixtures, comments or config, and for secrets shipped inside an app binary where they are readable by…
- **check_auth_and_authz**: Check that a change authorizes as well as authenticates — that knowing who someone is has not been mistaken for knowing what they may do — and that the server…
- **check_data_exposure**: Trace where sensitive data goes in a change — responses, logs, analytics, crash reports, third-party SDKs, device storage and backups — and flag what leaves th…
- **check_injection_and_redirects**: Check for injection through constructed queries, commands or markup, and for deep links and redirects that accept a destination from outside the app.
- **review_dependency_changes**: Scrutinise added, upgraded or downgraded dependencies for supply-chain risk, treating every addition as a permanent commitment and every downgrade as worth exp…
- **draft_security_report**: Assemble the security audit with the verdict first, credential exposure separated from everything else, and an explicit statement of what was not examined.

## Try asking

- Audit this diff before I merge it.
- We're storing the session token on the device — is this the right place for it?
- Check this Lambda handler for auth and validation gaps.
- This PR adds three npm packages. Anything worrying?
- Are we leaking anything into our analytics events here?

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Mobile Security Checker.

From FindAgent: https://findagent.cloud/agents/mobile-security-checker

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/mobile-security-checker

Reviewed by FindAgent on 2026-10-13.

This plugin connects to the agent hosted on FindAgent; its parts run there.
