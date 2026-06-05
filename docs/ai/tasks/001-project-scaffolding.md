# TASK-001: NestJS Project Scaffolding

Status: Active
Priority: P0

## Goal
Initialize the NestJS project with strict TypeScript, full module structure per architecture.md, and developer tooling (ESLint, Prettier, Jest).

## Scope
### In Scope
- `nest new` with TypeScript strict mode
- Module directory structure matching `docs/ai/architecture.md`
- ESLint + Prettier configuration
- Jest setup with Testcontainers support
- Docker Compose for local dev (PostgreSQL + Redis)
- VSCode/Cursor workspace settings

### Out of Scope
- Any business logic implementation
- Provider integrations
- Database migrations

## Checklist
- [ ] Initialize NestJS project
- [ ] Create module directories (auth, tenant, orders, payments, shipping, invoicing, webhooks, mcp)
- [ ] Configure ESLint + Prettier
- [ ] Configure Jest with TypeScript support
- [ ] Create Docker Compose (PostgreSQL 16, Redis 7)
- [ ] Add multi-stage Dockerfile
- [ ] Create Makefile
- [ ] Configure VSCode/Cursor settings

## Planning
Estimated effort: 2-3h
Dependencies: None
Suggested start: Next session
Deadline: -

## Notes
Reference `docs/ai/architecture.md` for module structure and `docs/ai/deployment.md` for Docker Compose config.
