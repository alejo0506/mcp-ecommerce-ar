# Contributing to mcp-ecommerce-ar

Thanks for contributing. This repo is a unified SaaS + MCP platform for Argentine e-commerce integrations.

## Before you start

1. Read `AGENTS.md`. It is the primary contract for agents.
2. Read `docs/ai/` for architecture, business rules, coding standards, testing strategy, and deployment.
3. Check `docs/ai/tasks/BACKLOG.md` for existing tasks.

## Branching & commits

- Branch from `main`: `feat/<NNN>-<description>` or `fix/<NNN>-<description>`.
- Commit messages: imperative, English, scoped: `feat(payments): add Mercado Pago Checkout Pro integration`.
- Squash on merge.

## Local setup

```bash
docker compose up -d
docker compose exec api npm run migration:run
docker compose exec api npm run seed
```

See `docs/ai/deployment.md` for full setup.

## Quality bar

Every contribution must:

- Pass `npm run lint` and `npm run typecheck`.
- Include tests (unit + integration minimum, e2e for new tools/flows).
- Respect tenant isolation — no IDOR vulnerabilities.
- Follow the Provider Abstraction Layer pattern for new integrations.

## Pull request

- Fill the PR template (`.github/PULL_REQUEST_TEMPLATE.md`).
- Link the related task from `docs/ai/tasks/` if applicable.
- Confirm tests are green.

## Code of conduct

Be kind, be specific, prefer examples to opinions.
