# Commit Strategy

## Format

```
<type>(<scope>): <imperative description>

<atomic justification — why, not what>

<footer — task reference, breaking changes>
```

### Type

| Type | When to use |
|------|-------------|
| `feat` | New feature, tool, provider, or endpoint |
| `fix` | Bug fix |
| `docs` | Documentation only (`docs/ai/`, README, etc.) |
| `refactor` | Code change that neither fixes nor adds |
| `test` | Adding or correcting tests |
| `chore` | Tooling, config, CI, dependencies |
| `perf` | Performance improvement |
| `style` | Formatting, linting — no logic change |

### Scope

Project-specific scopes. Use the module or layer affected:

| Scope | Area |
|-------|------|
| `payments` | Mercado Pago integration |
| `shipping` | Shipping providers and Smart Router |
| `invoicing` | AFIP/ARCA electronic invoicing |
| `mcp` | MCP Server tools, resources, prompts |
| `webhooks` | Inbound/outbound webhook engine |
| `auth` | Authentication and authorization |
| `tenant` | Multi-tenant management |
| `db` | Database schema, migrations |
| `deploy` | Docker, CI/CD, infrastructure |
| `config` | Environment, tooling configuration |
| `docs` | Documentation |
| `task` | Task management files (BACKLOG, templates) |

### Description

- Imperative mood: "add", "fix", "remove", not "added", "fixed", "removed".
- Lowercase after type/scope.
- No period at the end.
- Short — 72 characters max.

### Body (Atomic Justification)

Explain **why** the change exists, not **what** the code does (the diff shows the what).

Good:
```
feat(payments): add idempotency key validation

Mercado Pago requires idempotency keys on all transactional endpoints.
Without this, a network retry could create duplicate payments.
Responses are cached in Redis for 24h per the business rule in
docs/ai/business-rules.md.
```

Bad:
```
feat(payments): add idempotency key validation

Added a new guard that checks the Idempotency-Key header and
returns the cached response if found.
```

### Footer

Reference the task number when applicable:

```
Task: TASK-001
```

For breaking changes:

```
BREAKING CHANGE: describe what broke and migration path.
```

## Atomic Commits

One concern per commit. A commit is atomic when:

- It can be **reviewed in isolation** — a reviewer understands it without reading other commits.
- It **compiles and passes tests** at that point in history.
- It does **one logical thing**. If you find yourself writing "and" in the description, split.

### Good examples

```
feat(payments): add Mercado Pago Checkout Pro integration
fix(shipping): handle OCA API timeout with fallback
docs(architecture): add sequence diagrams for payment flow
test(payments): add idempotency integration tests
chore(deploy): add Docker Compose for local dev
```

### Bad examples

```
fix various stuff                      # no type, scope, or description
feat(payments): add MP and AFIP fixes  # two concerns in one commit
updated files                          # meaningless
```

## Workflow

1. Work on branch: `feat/NNN-description` or `fix/NNN-description`.
2. Commit atomically as you go (not one bulk commit at the end).
3. On squash-merge, the squashed message should read as one atomic change.

## Task Integration

When a task exists in `docs/ai/tasks/`, reference it:

```
feat(shipping): add Andreani provider

Implements IShippingProvider for Andreani API.
Supports quote, createLabel, and track operations.

Task: TASK-003
```
