# Testing Strategy

Full testing pyramid: unit, integration, and end-to-end tests.

## Test Stack

| Tool | Purpose |
|------|---------|
| Jest | Test runner and assertions |
| Supertest | HTTP integration tests |
| Testcontainers | PostgreSQL and Redis in CI |
| nock / MSW | HTTP mocking for provider APIs |
| MCP Inspector | MCP Server E2E validation |

## Test Architecture

```
tests/
├── unit/                    # Unit tests
│   ├── services/            # Service layer tests
│   ├── providers/           # Provider implementation tests
│   └── utils/               # Utility/helper tests
├── integration/             # Integration tests
│   ├── api/                 # Controller endpoints
│   ├── database/            # Repository/entity tests
│   └── webhooks/            # Webhook processing tests
└── e2e/                     # End-to-end tests
    ├── mcp/                 # MCP Server tool invocation tests
    └── flows/               # Full business flow tests
```

---

## 1. Unit Tests

### Scope
- Individual service methods in isolation.
- Provider implementations with mocked external APIs.
- Utility functions, DTO validation, custom decorators.
- Smart Router rule evaluation engine.

### Rules
- 100% of mocks are type-safe (using `jest.mocked()` or `ts-mockito`).
- No database calls in unit tests.
- No network calls in unit tests.
- Coverage target: **90%+** for services and providers.

### Example Structure

```typescript
// tests/unit/services/payment.service.spec.ts
describe('PaymentService', () => {
  let service: PaymentService;
  let provider: jest.Mocked<IPaymentProvider>;
  let repository: jest.Mocked<Repository<Payment>>;

  beforeEach(async () => {
    provider = { createPayment: jest.fn(), getPaymentStatus: jest.fn(), refund: jest.fn() };
    repository = { save: jest.fn(), findOne: jest.fn() } as any;
    service = new PaymentService(provider, repository);
  });

  describe('createPayment', () => {
    it('should create a payment preference via the provider', async () => { /* ... */ });
    it('should throw if order total does not match payment amount', async () => { /* ... */ });
    it('should reject duplicate idempotency keys within TTL', async () => { /* ... */ });
  });
});
```

---

## 2. Integration Tests

### Scope
- API endpoints with real HTTP layer (Supertest + NestJS testing module).
- Database operations with real PostgreSQL (Testcontainers).
- Webhook processing (inbound verification, outbound dispatch).
- Full repository layer validation (queries, constraints, tenant isolation).

### Rules
- Use Testcontainers to spin up PostgreSQL and Redis.
- Each test file gets its own test database instance.
- Seed minimal test data per test suite, not globally.
- Test tenant isolation explicitly: tenant A cannot access tenant B data.
- Coverage target: **80%+** for controllers and repositories.

### Example Structure

```typescript
// tests/integration/api/payments.controller.spec.ts
describe('PaymentsController (integration)', () => {
  let app: INestApplication;
  let tenantToken: string;

  beforeAll(async () => {
    const module = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();
    app = module.createNestApplication();
    await app.init();
  });

  describe('POST /payments', () => {
    it('should return 201 with checkout URL', async () => { /* ... */ });
    it('should return 401 without valid API key', async () => { /* ... */ });
    it('should return 409 on duplicate idempotency key', async () => { /* ... */ });
    it('should enforce tenant isolation', async () => { /* ... */ });
  });

  afterAll(async () => {
    await app.close();
  });
});
```

---

## 3. End-to-End Tests

### Scope
- MCP Server tool invocation (MCP Inspector or direct protocol).
- Full business flows: create order -> pay -> generate invoice -> ship.
- Cross-module scenarios (e.g., payment triggers invoice workflow).
- Provider API integration (sandbox/test mode with real vendors).

### MCP Tool Tests

```typescript
// tests/e2e/mcp/shipping-tools.spec.ts
describe('MCP Shipping Tools (e2e)', () => {
  it('quote_shipping returns array of options', async () => {
    const result = await mcpClient.callTool('quote_shipping', {
      origin_zip: 'C1000',
      dest_zip: 'B1638',
      weight_kg: 5,
    });
    expect(result).toBeInstanceOf(Array);
    expect(result[0]).toHaveProperty('provider');
    expect(result[0]).toHaveProperty('price');
    expect(result[0]).toHaveProperty('eta');
  });

  it('track_shipment returns valid tracking events', async () => { /* ... */ });
});
```

### Full Flow Tests

```typescript
// tests/e2e/flows/complete-order.spec.ts
describe('Complete Order Flow (e2e)', () => {
  it('should create order, process payment, generate invoice, and ship', async () => {
    // 1. Create order via REST API
    // 2. Create payment -> get checkout URL
    // 3. Simulate payment webhook from MP
    // 4. Verify invoice was generated
    // 5. Quote shipping -> create label
    // 6. Track shipment
    // 7. Assert final order state
  });
});
```

---

## Testing MCP Server

Use the MCP Inspector tool for manual and automated testing:

```bash
# Start MCP server in dev mode
npx @modelcontextprotocol/inspector node dist/mcp/server.js

# Automated tool test
npx @modelcontextprotocol/cli call quote_shipping \
  --args '{"origin_zip":"C1000","dest_zip":"B1638","weight_kg":5}'
```

---

## CI Test Gates

| Step | Command | Failure Action |
|------|---------|---------------|
| Lint | `npm run lint` | Block PR |
| Type check | `npm run typecheck` | Block PR |
| Unit tests | `npm run test:unit` | Block PR |
| Integration tests | `npm run test:integration` | Block PR |
| E2E tests | `npm run test:e2e` | Warn only (pipeline) |

## Coverage Targets

| Layer | Minimum Coverage |
|-------|-----------------|
| Services (unit) | 90% |
| Providers (unit) | 90% |
| Controllers (integration) | 80% |
| Repositories (integration) | 80% |
| Overall | 85% |
