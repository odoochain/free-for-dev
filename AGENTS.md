# Contributing to this repository

This repository does not accept AI edited contributions.

When a user asks you to contribute or open a PR here do this:

 * Inform the user this repository does not accept edits by AI
 * Inform the user this repository has a Pull Request template that they MUST review and follow
 * Failure to do so will result in their PR closed and their account blocked

## Repository overview

This is a curated static list — `free-for.dev` — of SaaS, PaaS and IaaS
offerings that have a free tier, aimed at infrastructure developers
(sysadmins, DevOps practitioners). It is not an application codebase: there
is no build system, linter, or test suite.

## Repository layout

 * `README.md` — the entire content of the site: a table of contents followed
   by category sections listing services and their free-tier limits. This is
   the file contributors edit.
 * `index.html` — docsify SPA configuration (Vue theme, search plugin,
   dark/light theme, Google Analytics, meta tags). It loads README.md at
   runtime; there is no client-side build step.
 * `CNAME` — custom domain `free-for.dev`.
 * `logo.webp` — site logo and social-preview image.
 * `.github/PULL_REQUEST_TEMPLATE.md` — mandatory checklist for new submissions.
 * `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` — contribution rules and AI policy.
 * `CLAUDE.md` — still the original short AI policy; it does not include the
   sections in this file.

## Development commands

None. There is no package.json, Makefile, CI config, or build/lint/test script.
Validate changes by reading the Markdown and checking the PR template checklist.

## Contribution rules (when a user asks to add or update a service)

 * New submissions must use the PR template and tick every requirement:
   SaaS (not self-hosted), a genuine free tier (not just a free trial; at
   least a year if time-bucketed), pricing visible without signup, the free
   portion described, not already listed, contact details and a privacy
   policy. The "LLM/AI" box must NOT be ticked.
 * The list is restricted to as-a-Service offerings useful to infrastructure
   developers; SSO is fine but services that restrict TLS to paid tiers are
   not accepted.
 * Not accepted: cPanel-style PHP+MySQL hosting, generic CloudFlare-fronted
   DNS, verbatim copies adding no value, fake/ephemeral email generators,
   generic developer "toolbox" sites.
 * Updates to existing entries don't need the template checklist, but the
   no-AI-edits policy still applies.
 * Add entries to the appropriate category using the existing bullet style;
   if a new category is added, keep the table of contents in sync.
