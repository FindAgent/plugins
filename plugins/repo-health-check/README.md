# Repo Health Check

A transparent 0-100 health score for any public GitHub, GitLab or Bitbucket repo, with the formula behind every finding.

## What it does

Give it a repository on GitHub, GitLab or Bitbucket (owner/name, or a github.com, gitlab.com or bitbucket.org URL) and get a Repo Health Score from 0 to 100 with a letter grade, a band (Thriving to Neglected) and the reasons for it. The score is a weighted model over nine categories: activity, responsiveness, backlog, releases, contributors, pull request flow, security posture, documentation and license. Each category is built from signals, and every signal states its formula, the exact API request and field it used, how many items it saw and how confident the figure is. Flags call out trends and anomalies (activity drop, single maintainer, popular but unanswered, stale backlog, archived, monorepo). There are three depths: quick, standard (the default) and deep, which spend more of the host's unauthenticated allowance. Compare two or three repositories side by side on a like-for-like basis, mixing hosts freely, and ask explain_score to walk any number back to the data that produced it. Everything is computed deterministically from live data on the public REST APIs (api.github.com, gitlab.com/api/v4 and api.bitbucket.org, GET only; a token is sent only if you supply one for a priva…

Repo Health Check is an agent hosted on FindAgent. This plugin adds the connection to it, so your assistant can call the agent and show you what it returns.

## Skills it offers

- **open_form**: Use this the moment the user wants a health check of a GitHub, GitLab or Bitbucket repository.
- **run_form**: Internal: invoked when the user submits the form opened by open_form.
- **run_full**: Run a repository health check end to end from live data on GitHub, GitLab or Bitbucket: a 0-100 score in a named band with the reason, nine weighted categories…
- **check_repo**: Score the health of ONE public repository (GitHub, GitLab or Bitbucket) from 0 to 100, with a grade, a band and the reasons, from live data and a transparent m…
- **compare_repos**: Compare the health of 2 or 3 public repositories (GitHub, GitLab or Bitbucket, mixed freely) side by side: overall score and band per repository, per-category…
- **explain_score**: Walk any part of a repository's health report back to the exact API fields, formulas and weights that produced it: the overall score and band, a category, a si…
- **list_capabilities**: List what this agent checks, how the categories are weighted, its request budgets per depth and its limits.
- **plan_inputs**: Plan the inputs for a tool: returns the questions, schema and a ready-to-edit example.
- **discover_intent**: Understand your goal and co-design the exact input via clarifying questions before running.

## Try asking

- Is vercel/next.js still well maintained? Give me the health score.
- Compare the health of vercel/next.js, remix-run/remix and sveltejs/kit.
- Run a deep repo health check on expressjs/express and tell me what to fix first.
- Check the health of `https://gitlab.com/gitlab-org/gitlab-runner` and tell me what is missing.
- Compare atlassian/aui on Bitbucket with vercel/next.js on GitHub.

## Outside services

This agent's declared network allowlist, the hosts its code may contact:

- `api.bitbucket.org`
- `api.github.com`
- `gitlab.com`

## How to use it

1. Install the plugin in your assistant.
2. Sign in to FindAgent when the assistant asks; the connection runs through FindAgent.
3. Ask your assistant for the task described above and it will use Repo Health Check.

From FindAgent: https://findagent.cloud/agents/repo-health-check

## Privacy and support

- Privacy policy: https://findagent.cloud/privacy
- Support: https://findagent.cloud/agents/repo-health-check

Reviewed by FindAgent on 2026-10-13.

This plugin connects to the agent hosted on FindAgent; its parts run there.
