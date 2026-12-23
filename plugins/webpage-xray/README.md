# Webpage X-Ray

X-ray any page: SEO, accessibility, security, speed, UX, AI-search readiness and the hidden issues nobody checks

## What it does

Audits a web page you supply: 197 documented rules across SEO, accessibility, security headers, performance, UX, GEO (will generative engines trust and cite this page?), AIO (can an answer engine lift a clean answer from it?) and a hidden-issues category for defects that look fine on screen (leaked staging URLs, template debris, garbled text, controls that submit nothing, secrets in URLs). Each finding cites its evidence and a precise fix. It has no network access: your assistant fetches the page and passes the HTML, optional response headers and the URL. Anything that cannot be judged from that input is reported as not checked with the reason, never as a zero. Produces a 0-100 score from a transparent model with per-category confidence, a top-3 fix-first list, a prioritised markdown report, and a rule-by-rule comparison of two audits. Never produces a Lighthouse number.

Webpage X-Ray is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Skills it offers

- **audit_page**: Run the full audit (SEO, accessibility, security, performance, UX, GEO, AIO and hidden issues) on a page you supply: score 0-100 with category sub-scores and c…
- **check_seo**: Run only the SEO rules (title, meta description, canonical, robots, hreflang, structured data, Open Graph, headings, links) on the supplied HTML.
- **check_accessibility**: Run only the accessibility rules (WCAG 2.2 static checks: alt text, labels, landmarks, ARIA validity, names, tables, media) on the supplied HTML.
- **check_security_headers**: Run only the security rules: CSP parsing, HSTS, cookie flags, framing, CORS and disclosure headers (judged only when headers are supplied), plus HTML-level che…
- **check_performance_hints**: Run only the performance hints derivable from HTML and headers: render-blocking resources, preload/preconnect, third parties, images, fonts, DOM size, compress…
- **check_ux**: Run only the UX rules: form input types, submit controls, button labels, password-manager friendliness, open dialogs, wall-of-text paragraphs, fake lists, navi…
- **check_ai_visibility**: Run only the AI-visibility rules: GEO (authorship, dates, publisher entity and sameAs, citations, trust pages, clean canonical, content present without JavaScr…
- **check_hidden_issues**: Run only the hidden-issue rules: defects that look fine on screen.
- **compare_audits**: Compare two audit_page results rule by rule: what regressed, what improved, what still fails, with a plain-language verdict.
- **explain_finding**: Explain one rule id (for example SEC-002 or A11Y-013): why it matters, the standard it comes from, how it is detected and the precise fix, plus the exact nodes…
- **plan_inputs**: Plan the inputs of a tool: returns the questions, JSON schema and an example for audit_page (or another tool).
- **open_form**: Use this the moment the user wants to run this agent on their own input.

## Try asking

- Audit `https://example.com` for SEO, accessibility and UX and tell me what to fix first.
- Will ChatGPT or Google AI Overviews be able to cite this page? Check its GEO and AIO signals.
- Look for hidden problems on this page: staging links, broken anchors, garbled text, secrets in URLs.
- Check the security headers of this page and explain each finding.
- Compare these two audits and tell me what regressed.

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Webpage X-Ray.

From FindAgent: https://findagent.cloud/agents/webpage-xray

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/webpage-xray

Reviewed by FindAgent on 2026-12-23.

This plugin connects to the agent hosted on FindAgent; its parts run there.
