# AGENTS.md — mcp-ecommerce-ar

Primary agent contract for this repository.

## Session Handoff Protocol

### On Session Start

1. Read `docs/ai/session-log.md` to understand current state.
2. Read `docs/ai/handoff-template.md` for the handoff format.
3. Read `docs/ai/` for architectural context (architecture, business-rules, coding-standards, testing-strategy, deployment, glossary).

### On Session End

1. Capture current state using `docs/ai/handoff-template.md`.
2. Append the completed entry to `docs/ai/session-log.md`.

## Repository Inspection Order

1. `README.md`
2. `docs/` directory (especially `docs/ai/*.md`)
3. This file (`AGENTS.md`)
4. `CONTRIBUTING.md` (if exists)
5. PR templates (`.github/PULL_REQUEST_TEMPLATE.md`)
6. Task runners (`Makefile`, `package.json`)
7. `devcontainer.json` and CI workflows
8. Configuration files

## Task Management

Tasks live in `docs/ai/tasks/`. Workflow:

### Creating a Task
1. Copy `docs/ai/tasks/TASK_TEMPLATE.md` → `docs/ai/tasks/NNN-description.md`.
2. Assign next sequential number.
3. Add entry to `docs/ai/tasks/BACKLOG.md` with priority and status.

### Starting a Task
1. Set status to `Active` in the task file and `BACKLOG.md`.
2. Branch: `feat/NNN-short-description`.

### Completing a Task
1. Mark all checklist items done.
2. Set status to `Done`.
3. Move entry to `Done` section in `BACKLOG.md`.
4. Commit with message: `feat(NNN): description`.

## Standards

- All code, comments, commits, and docs in **English**.
- Conventional Commits: `<type>(<scope>): <description>`.
- NaNLABS coding conventions per `docs/ai/coding-standards.md`.
- No emojis in committed Markdown or code.
