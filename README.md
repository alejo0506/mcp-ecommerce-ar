# mcp-ecommerce-ar

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue)](https://www.typescriptlang.org/)
[![MCP](https://img.shields.io/badge/MCP-Compatible-green)](https://modelcontextprotocol.io/)

Unified MCP Server and integration layer for Argentine e-commerce. Simplifies integration with Mercado Pago, local shipping operators (Andreani, OCA, Correo Argentino), and electronic invoicing (ARCA/AFIP). Exposes a single standardized interface for both traditional B2B SaaS applications and AI agents.

## Features

- **Unified Payments:** Direct Mercado Pago integration (Checkout Pro and API) with automatic idempotency handling and webhook validation.
- **Smart Shipping (in progress):** Multi-carrier quoting and label generation (Andreani, OCA, Correo Argentino) with rule-based routing.
- **Tax Compliance (in progress):** Automatic electronic invoice generation via WSFEv1 (ARCA/ex-AFIP).
- **AI-First:** Native MCP tools and resources so models like Claude or ChatGPT can execute e-commerce operations autonomously.
- **Multi-Tenant:** Database designed from the ground up to support multiple merchants in a single instance.

## MCP Tools

Once your AI agent connects to this server, it gains access to:

| Tool | Description |
|------|-------------|
| `quote_shipping` | Quote shipping costs by origin/destination zip code and weight |
| `create_payment_link` | Generate a Mercado Pago payment preference |
| `track_shipment` | Get current status of a domestic shipment |

## Quick Start

```bash
# Clone and enter
git clone https://github.com/TU_USUARIO/mcp-ecommerce-ar.git
cd mcp-ecommerce-ar

# Start services (PostgreSQL + Redis + API)
docker compose up -d

# Run migrations
docker compose exec api npm run migration:run
```

See `docs/ai/deployment.md` for full local setup details.

## Documentation

All agent-facing and developer documentation lives in `docs/ai/`:

| Document | Description |
|----------|-------------|
| `architecture.md` | Stack, component diagram, data flows, AWS infrastructure |
| `business-rules.md` | Domain rules with examples (payments, shipping, invoicing, webhooks) |
| `coding-standards.md` | NaNLABS conventions adapted for NestJS + MCP |
| `testing-strategy.md` | Unit, integration, and e2e testing strategy |
| `deployment.md` | Docker Compose local setup + production EKS notes |
| `glossary.md` | Domain terminology (AFIP, CAE, WSAA, MCP, etc.) |
| `handoff-template.md` | Agent-to-agent session handoff protocol |
| `session-log.md` | Session history for agent context continuity |
| `tasks/` | Task backlog with templates (no external tools required) |

## Architecture Overview

```
[ AI Agents ]         [ SaaS Clients ]
     |                       |
[MCP Server]           [API Gateway]
     |                       |
     +----------+------------+
                |
       [ NestJS Core ]
       [Provider Layer]
          |     |     |
      MP   Shipping  AFIP
```

See `docs/ai/architecture.md` for the full component diagram and data flows.

## Contributing

1. Read `AGENTS.md` — the primary contract for AI agents working in this repo.
2. Check `docs/ai/tasks/BACKLOG.md` for planned work.
3. Follow the guidelines in `CONTRIBUTING.md`.

## License

Apache 2.0. See `LICENSE`.
