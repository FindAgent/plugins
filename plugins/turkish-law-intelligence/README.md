# Turkish Law Intelligence

Turkish-law research and drafting skills with deterministic calculation and official-source tools.

## What it does

Turkish Law Intelligence is one agent for legal professionals and informed users working under the law of the Republic of Türkiye. Its instructions cover 39 legal specialties (civil, criminal, labor, commercial, administrative, tax, family, property, enforcement, intellectual property and more) with a strict source discipline: no invented statutes, case numbers or quotations, and nothing called verified until the source was opened. Its tools do the parts that must be exact: Decimal interest, severance, notice-period and annual-leave arithmetic, calendar-day counting, line and clause-level contract comparison, article-version lookup from records you supply, and read-only access to a fixed list of official Turkish legal sources. The tools never choose a legal rate, ceiling, tariff or deadline for you, report every failure as what it is, and keep no state. Findings must be checked against current official sources; case-law search is a hand-off to the official portals, not a database. It does not replace a lawyer's professional judgment and does not guarantee outcomes.

Turkish Law Intelligence is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Skills it offers

- **open_form**: Open the input form LAST, never first.
- **run_form**: Internal: invoked when the user submits the form opened by open_form.
- **run_full**: Run one of this agent's deterministic tasks end to end by name (calculations, text and clause comparison, version lookup, official-source reads) and return its…
- **list_capabilities**: List every task this agent can run, the official hosts it can reach, and what it deliberately does not do.
- **plan_inputs**: Plan the inputs for a task before running it: returns the questions, the schema and a ready-to-edit example.
- **discover_intent**: Use when the user states a goal in their own words ('kıdem tazminatını hesapla').
- **calculate_simple_interest**: Use for plain simple-interest arithmetic: principal × annual rate × days / day basis, Decimal-exact.
- **calculate_calendar_days**: Use to count elapsed and inclusive calendar days between two ISO dates.
- **sum_amount_items**: Use to total line items (quantity × unit amount) with Decimal arithmetic and a per-item breakdown.
- **compare_contract_versions**: Use for a plain line-by-line diff of two contract or pleading texts.
- **compare_contracts_by_clause**: Use to compare two contract versions clause by clause.
- **calculate_severance**: Use to compute severance pay (kıdem tazminatı) arithmetic from gross monthly pay, service days and the ceiling in force on the termination date.

## Try asking

- Analyze this dispute from both claimant and respondent perspectives, build a litigation strategy and identify the burden of proof.
- Calculate the severance pay item by item for a worker with 1460 days of service, showing inputs, formulas and assumptions.
- Compare these two versions of a contract clause by clause and flag the high-risk changes.
- Audit my draft pleading for procedural defects, limitation periods, evidence gaps and citation problems.
- Which notice period applies after 900 days of service, and what should I double-check?

## Outside services

This agent's declared network allowlist, the hosts its code may contact:

- `emsal.uyap.gov.tr`
- `emsal.uyusmazlik.uyap.gov.tr`
- `hudoc.echr.coe.int`
- `karararama.yargitay.gov.tr`
- `kararlarbilgibankasi.anayasa.gov.tr`
- `kyb.uyap.gov.tr`
- `mevzuat.adalet.gov.tr`
- `www.danistay.gov.tr`
- `www.kvkk.gov.tr`
- `www.mevzuat.gov.tr`
- `www.rekabet.gov.tr`
- `www.resmigazete.gov.tr`
- `www.tbmm.gov.tr`

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Turkish Law Intelligence.

From FindAgent: https://findagent.cloud/agents/turkish-law-intelligence

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/turkish-law-intelligence

Reviewed by FindAgent on 2026-12-23.

This plugin connects to the agent hosted on FindAgent; its parts run there.
