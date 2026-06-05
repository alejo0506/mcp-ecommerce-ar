# PULL_REQUEST_TEMPLATE.md

<!-- Use Fixes / Closes / Resolves to auto-link issues -->
Fixes #

## Why

<!-- Why are you opening this PR? Cover:
     - Use case — what made you write this?
     - Pain being addressed — user problem, tech debt, prod issue, or unblocker. -->

## What

<!-- Describe the change from a user's perspective, not in code terms.
     Examples:
     - "New MCP tool: `quote_shipping` accepts origin/dest zip and weight"
     - "Smart Router now supports conditions based on dest_zip prefix"
     - "Webhook engine adds exponential backoff with DLQ fallback" -->

## Surface area

<!-- Check every box that applies -->

- [ ] **New MCP tool** — new tool in the MCP Server
- [ ] **New REST endpoint** — new or changed API route
- [ ] **New provider** — new integration (payment, shipping, invoicing)
- [ ] **Schema change** — migration required
- [ ] **Config / env** — new env var or configuration
- [ ] **Docs** — `docs/ai/` or README update
- [ ] **None** — internal refactor, tests, or chore only

## Validation

<!-- What you actually ran. Minimum: lint + typecheck + tests -->

- [ ] `npm run lint`
- [ ] `npm run typecheck`
- [ ] `npm run test`
- [ ] Manual verification (describe what you tested):

## Related task

<!-- Link to task in docs/ai/tasks/ if applicable -->
