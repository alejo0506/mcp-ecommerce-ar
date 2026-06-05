# Coding Standards

This project follows NaNLABS conventions adapted for the NestJS + MCP e-commerce ecosystem.

## Language

- All code, comments, commit messages, and documentation must be in **English**.
- Identifiers (variables, functions, classes, files) use English names.
- No emojis in committed Markdown or code.

## Repository Inspection Order

Agents entering this repository must read files in this order:
1. `README.md`
2. `docs/` directory (especially `docs/ai/*.md`)
3. `AGENTS.md` or `.claude/CLAUDE.md`
4. `CONTRIBUTING.md`
5. PR templates (`.github/PULL_REQUEST_TEMPLATE.md`)
6. Task runners (`Makefile`, `package.json`)
7. `devcontainer.json` and CI workflows
8. Configuration files

## TypeScript Rules

### Strict Mode

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true
  }
}
```

### Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Classes | PascalCase | `MercadoPagoProvider` |
| Interfaces | `I` prefix + PascalCase | `IPaymentProvider` |
| Types | PascalCase | `ShippingQuoteRequest` |
| Variables | camelCase | `paymentService` |
| Functions | camelCase | `createPayment()` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| Files | kebab-case | `mercadopago-provider.ts` |
| Modules | kebab-case | `shipping.module.ts` |
| DTOs | PascalCase + `Dto` suffix | `CreatePaymentDto` |
| Enums | PascalCase | `PaymentStatus` |
| Enum values | UPPER_SNAKE_CASE | `PaymentStatus.PAID` |

### Quotes

- Use **single quotes** for strings. Non-negotiable.
- Only use double quotes for JSON strings or strings containing single quotes.

### Imports

```typescript
// External packages first, separated by blank line
import { Injectable } from '@nestjs/common';
import { Repository } from 'typeorm';

// Internal modules next
import { Tenant } from './entities/tenant.entity';
import { PaymentService } from './payment.service';

// Type-only imports
import type { PaymentPreference } from './interfaces/payment.interface';
```

### Error Handling

- Use NestJS exception filters for HTTP errors.
- Domain errors use custom exception classes extending `DomainException`.
- Never swallow errors. Always log and re-throw or handle explicitly.

```typescript
export class PaymentFailedException extends DomainException {
  constructor(paymentId: string, reason: string) {
    super(`Payment ${paymentId} failed: ${reason}`);
  }
}
```

## NestJS Conventions

### Module Structure

Each domain module follows the standard NestJS pattern:

```
modules/<domain>/
├── <domain>.module.ts          # @Module decorator
├── <domain>.service.ts         # Business logic
├── <domain>.controller.ts      # REST endpoints (if exposed)
├── interfaces/                 # Typed contracts
│   └── i<domain>-provider.ts   # Provider abstractions
├── providers/                  # Concrete implementations
│   └── <vendor>-provider.ts
├── entities/                   # TypeORM entities
│   └── <entity>.entity.ts
└── dto/                        # Data Transfer Objects
    └── create-<entity>.dto.ts
```

### Provider Pattern

```typescript
// interface
export interface IShippingProvider {
  quote(request: ShippingQuoteRequest): Promise<ShippingQuote[]>;
  createLabel(request: ShippingLabelRequest): Promise<ShippingLabel>;
  track(trackingNumber: string): Promise<TrackingEvent[]>;
}

// implementation
@Injectable()
export class AndreaniProvider implements IShippingProvider {
  constructor(
    @InjectMapper() private readonly mapper: ProviderMapper,
    @InjectLogger() private readonly logger: Logger,
  ) {}

  async quote(request: ShippingQuoteRequest): Promise<ShippingQuote[]> {
    // implementation
  }
}
```

### Dependency Injection

- Use constructor injection exclusively.
- Use `@Inject()` decorator only when the token is custom (non-class).
- Prefer `@Injectable()` scoped to `DEFAULT` (singleton) unless stateful.

## Testing Conventions

- Tests live in `tests/` directories **sibling to `src/`**, not inside `src/`.
- File naming: `<module>.service.spec.ts`, `<module>.controller.spec.ts`.
- Test files must NOT be inside `src/`.

```bash
src/modules/payment/
tests/
  payment.service.spec.ts
  payment.controller.spec.ts
```

## Git Conventions

### Commit Messages

Use **Conventional Commits**:

```
<type>(<scope>): <imperative description>

Optional body explaining why.
```

Types: `feat`, `fix`, `docs`, `refactor`, `chore`, `test`, `style`, `perf`.

Examples:
```
feat(payments): add Mercado Pago Checkout Pro integration
fix(shipping): handle timeout on OCA quote request
docs(architecture): add provider pattern documentation
```

### Branching

- Branch from `main`: `feat/<scope>-<description>`, `fix/<scope>-<description>`.
- Squash on merge.

## Shell Scripts

- Use `set -euo pipefail`.
- Idempotent and safe to re-run.
- OS detection before package manager calls.
- Print clear human-readable error messages.

## Agent Delegation

Available NaNLABS subagents (`@name`):
- `@nanlabs-architect` — system design and architecture decisions
- `@nanlabs-code-reviewer` — code quality review
- `@nanlabs-security-reviewer` — security audit
- `@nanlabs-database-reviewer` — SQL and database review
- `@nanlabs-planner` — feature planning and task breakdown
- `@nanlabs-tdd-guide` — TDD workflow
- `@nanlabs-build-error-resolver` — build/CI error diagnosis
- `@nanlabs-performance-optimizer` — performance analysis

## Validation

Before committing, run:
```bash
npm run lint        # ESLint
npm run typecheck   # tsc --noEmit
npm run test        # Jest
```
