# Business Rules

## Multi-Tenancy

### Organization Hierarchy

```
Organization
  └── Tenants (e.g., "Production", "Staging")
       └── Users
            └── Roles (OWNER, DEVELOPER, BILLING, SUPPORT)
```

### Isolation Model

- **Logical isolation only**: All tables carry `tenant_id`. No per-tenant database or schema.
- `tenant_id` is injected automatically via middleware on every request.
- All queries MUST filter by `tenant_id` to prevent IDOR (Insecure Direct Object Reference).

### Secrets Isolation

- Provider credentials are encrypted with AES-256-GCM per row.
- Master key stored in AWS KMS.
- A tenant cannot access another tenant's credentials.

### RBAC Rules

| Role | Permissions |
|------|------------|
| OWNER | Full access. Manage users, billing, delete tenant |
| DEVELOPER | Read/write orders, payments, shipping. Cannot access credentials or billing |
| BILLING | Read billing data only |
| SUPPORT | Read orders, shipments, invoices. Cannot mutate |

---

## Payment Rules (Mercado Pago)

### Payment Methods

| Method | Use Case | Flow |
|--------|----------|------|
| Checkout Pro | Redirect to MP | Client -> API -> MP Checkout URL -> Redirect -> Webhook callback |
| Checkout API | Transparent checkout (same page) | Client -> API -> Token -> Charge -> Webhook callback |

### Payment Flow Rules

1. A payment can only be created for a valid order.
2. Payment amount must match order total exactly (no partial payments for MVP).
3. Payment statuses:
   - `PENDING` -> `PAID` -> `REFUNDED`
   - `PENDING` -> `CANCELLED`
   - `PENDING` -> `EXPIRED` (24h TTL)
4. On `PAID` status, dispatch event to trigger invoice generation (asynchronous).

### Idempotency Rules

```json
{
  "rule": "All transactional payment endpoints require Idempotency-Key header",
  "cache_ttl": "24 hours",
  "behavior": "Return cached response on duplicate key within TTL"
}
```

### Webhook Security Rule

```typescript
// Never trust webhook payload body directly.
// Always read the resource ID from the notification,
// then GET the provider API to verify actual status.
async function handleMpWebhook(notification: MpNotification) {
  const paymentId = notification.resource.id;
  const actualStatus = await mercadoPagoApi.getPayment(paymentId);
  // Only mutate DB based on actualStatus, not notification body
}
```

---

## Shipping Rules (Smart Router)

### Quote Fan-Out

On `quoteShipping()`:
1. Fan-out request to ALL enabled providers concurrently.
2. Collect responses with timeout (5s per provider).
3. Apply tenant shipping rules to filter/sort results.
4. Return sorted array of `{ provider, price, eta, service_type }`.

### Rule Engine

Rules are configured per tenant as a JSON array. Evaluated in order. First match wins.

```json
[
  {
    "name": "Heavy goes to Andreani",
    "priority": 1,
    "conditions": {
      "weight_kg": { "gt": 15 }
    },
    "action": "force_provider",
    "provider": "andreani"
  },
  {
    "name": "Buenos Aires uses OCA",
    "priority": 2,
    "conditions": {
      "dest_zip": { "pattern": "^B" }
    },
    "action": "force_provider",
    "provider": "oca"
  },
  {
    "name": "Cheapest for everything else",
    "priority": 3,
    "conditions": {},
    "action": "cheapest"
  }
]
```

### Provider Interfaces

Every provider implements the same interface:

```typescript
interface IShippingProvider {
  quote(request: ShippingQuoteRequest): Promise<ShippingQuote[]>;
  createLabel(request: ShippingLabelRequest): Promise<ShippingLabel>;
  track(trackingNumber: string): Promise<TrackingEvent[]>;
}
```

---

## Invoicing Rules (AFIP/ARCA)

### WSAA Ticket Management

```json
{
  "rule": "Ticket de Acceso (TA) must be renewed before expiry",
  "mechanism": "Cron job runs every 12 hours, renews all tenants' tickets",
  "grace_period": "30 minutes before expiry",
  "on_failure": "Emit alert, queue for manual renewal"
}
```

### Invoice Generation Rules

1. Invoice is created ASYNCHRONOUSLY when order status changes to `PAID`.
2. Worker flow:
   - Verify WSAA ticket is valid (renew if expired).
   - Call AFIP WSFEv1 to obtain CAE.
   - Generate PDF invoice.
   - Store PDF in S3.
   - Update order with `{ cae, cae_vto, pdf_url }`.
   - Notify tenant via outbound webhook.
3. Retry policy: 3 attempts with exponential backoff (1m, 5m, 30m).
4. If AFIP is down after 3 retries: set invoice status to `PENDING_RETRY`, alert tenant.

---

## Webhook Rules (Outbound)

### Delivery Rules

- Events published to EventBridge / RabbitMQ.
- Workers consume and dispatch HTTP POST to tenant registered URLs.
- Max 3 retries: 1m, 5m, 30m.
- After retries exhausted: event goes to DLQ (Dead Letter Queue).
- Tenant can manually replay from Dashboard.

### Supported Events

```typescript
type WebhookEventType =
  | "payment.paid"
  | "payment.refunded"
  | "shipment.label_created"
  | "shipment.in_transit"
  | "shipment.delivered"
  | "invoice.generated"
  | "invoice.failed";
```

### Payload Format

```json
{
  "event": "payment.paid",
  "tenant_id": "tn_abc123",
  "data": {
    "order_id": "ord_456",
    "payment_id": "pay_789",
    "amount": 15000.00,
    "currency": "ARS",
    "timestamp": "2026-06-05T14:30:00Z"
  },
  "signature": "sha256-of-payload-with-tenant-secret"
}
```

---

## Rate Limiting Rules

| Layer | Limit | Scope |
|-------|-------|-------|
| API Gateway | 100 req/min | Per IP |
| Payment creation | 10 req/min | Per tenant |
| Shipping quote | 30 req/min | Per tenant |
| Webhook dispatch | 50 req/min | Per tenant |
| MCP tools | 60 req/min | Per API key |

---

## Pricing Plan Rules

| Plan | Requests | Smart Routing | AFIP Invoicing | Webhooks | SLA |
|------|----------|---------------|----------------|----------|-----|
| Hobby | 100/mo | No | No | No | None |
| Growth ($49/mo) | 5,000/mo | Yes | Yes | Yes (1 target) | 99.5% |
| Enterprise ($499/mo) | Custom | Yes | Yes | Yes (unlimited) | 99.9% |
