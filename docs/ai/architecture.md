# Architecture

## Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Runtime | Node.js + TypeScript | Ecosistema MCP optimizado nativamente para TS. Tipado estricto obligatorio para transacciones financieras |
| Framework | NestJS | Inyección de dependencias (DI) + patrón Strategy para ecosistema de proveedores extensible |
| Database | PostgreSQL | Multi-tenancy lógico con tenant_id en tablas críticas |
| Cache | Redis | Idempotencia (24h TTL), sesiones, rate limiting |
| Message Broker | RabbitMQ / Amazon EventBridge | Webhooks de salida y eventos asíncronos |
| MCP Protocol | Model Context Protocol | Exposición nativa para agentes de IA (Claude Desktop, Cursor, agentes autónomos) |
| API | REST + OpenAPI 3.0 | Pública para clientes SaaS, SDKs en TypeScript y Python |
| Cloud | AWS (EKS, RDS, ElastiCache, S3) | Infraestructura cloud-native escalable |

## Component Architecture

```
[ IA Agents (Claude/Custom) ]   [ SaaS Clients / Frontends ]
          |                               |
          v (MCP Protocol)                v (REST / GraphQL API)
+-------------------------+   +-------------------------+
|      MCP Server         |   |      API Gateway        |
| (Tools, Prompts, Res.)  |   | (Rate Limiting, Auth)   |
+-------------------------+   +-------------------------+
          |                               |
          +--------------+----------------+
                         |
+-------------------------------------------------------+
|                 NestJS Application Core               |
|                                                       |
|  +-------------+  +-------------+  +---------------+  |
|  | Tenant Mgt  |  | Auth/AuthZ  |  | Webhook Engine|  |
|  +-------------+  +-------------+  +---------------+  |
|                                                       |
|  +-------------------------------------------------+  |
|  |                 Provider Abstraction Layer        |  |
|  |  [Payments] [Shipping] [Invoicing] [Marketplace]|  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
        |                  |                 |
+---------------+  +---------------+  +---------------+
| Mercado Pago  |  | Andreani/OCA  |  |  AFIP (SOAP)  |
+---------------+  +---------------+  +---------------+
```

## Module Structure (NestJS)

```
src/
├── main.ts                          # Bootstrap
├── app.module.ts                    # Root module
├── common/                          # Shared utilities
│   ├── decorators/                  # @Tenant, @CurrentUser, etc.
│   ├── filters/                     # Exception filters
│   ├── guards/                      # Auth, RBAC guards
│   ├── interceptors/                # Logging, transformation
│   ├── middleware/                   # Tenant resolution
│   └── pipes/                       # Validation pipes
├── config/                          # Configuration modules
│   ├── database/                    # TypeORM / Prisma setup
│   ├── redis/                       # Cache configuration
│   └── mcp/                         # MCP Server configuration
├── modules/
│   ├── tenant/                      # Multi-tenant management
│   │   ├── tenant.module.ts
│   │   ├── tenant.service.ts
│   │   ├── tenant.controller.ts
│   │   └── entities/
│   ├── auth/                        # JWT + API Keys
│   │   ├── auth.module.ts
│   │   ├── strategies/             # JWT, API Key strategies
│   │   └── guards/
│   ├── orders/                      # Order management
│   │   ├── order.module.ts
│   │   ├── order.service.ts
│   │   ├── order.controller.ts
│   │   ├── entities/
│   │   └── dto/
│   ├── payments/                    # Payment processing
│   │   ├── payment.module.ts
│   │   ├── payment.service.ts
│   │   ├── providers/              # MercadoPagoProvider
│   │   └── interfaces/             # IPaymentProvider
│   ├── shipping/                    # Shipping + Smart Router
│   │   ├── shipping.module.ts
│   │   ├── shipping.service.ts
│   │   ├── smart-router.service.ts
│   │   ├── providers/              # Andreani, OCA, Correo Argentino
│   │   └── interfaces/             # IShippingProvider
│   ├── invoicing/                   # AFIP electronic invoicing
│   │   ├── invoicing.module.ts
│   │   ├── invoicing.service.ts
│   │   ├── ticket-manager.ts       # WSAA ticket renewal
│   │   └── providers/
│   ├── webhooks/                    # Inbound + outbound webhooks
│   │   ├── webhook.module.ts
│   │   ├── inbound/                # Receive webhooks (MP, etc.)
│   │   └── outbound/               # Dispatch to tenant URLs
│   └── mcp/                         # MCP Server
│       ├── mcp.module.ts
│       ├── tools/                   # quote_shipping, create_payment, track_shipment
│       ├── resources/               # tenant://catalog, tenant://shipping-rules
│       └── prompts/                 # diagnose_integration_error
└── database/
    ├── migrations/
    └── seeds/
```

## Data Flows

### Payment Flow (Mercado Pago)

```
1. Client -> POST /payments (amount, email, items)
2. PaymentService -> MercadoPagoProvider.createPreference()
3. MP returns checkout URL -> returned to client
4. Client redirects to MP Checkout Pro
5. MP sends webhook -> POST /webhooks/mercadopago
6. WebhookEngine reads resource ID -> GET MP API (server-side verify)
7. Payment status updated in DB
8. Event published to EventBridge/RabbitMQ
9. If PAID -> dispatch InvoiceWorker
```

### Shipping Flow (Smart Routing)

```
1. Client -> POST /shipping/quote (origin_zip, dest_zip, weight)
2. ShippingService -> fan-out to all shipping providers
3. SmartRouter evaluates tenant JSON rules:
   - weight > 15kg -> Andreani
   - dest_zip starts with "1" -> OCA
   - else -> cheapest option
4. Return sorted array of options with prices and ETAs
5. Client selects -> POST /shipping/label (provider_id, option_id)
6. Provider.createLabel() -> returns tracking number
```

### Invoicing Flow (AFIP)

```
1. Order changes to PAID -> event dispatched
2. InvoiceWorker picks up event
3. Checks WSAA ticket validity (auto-renewed by Cron)
4. Calls AFIP WSFEv1 -> obtains CAE
5. Generates PDF invoice
6. Stores in DB + S3
7. Notifies tenant via outbound webhook
```

## Database Schema

### Core Entities

```
[Tenant] 1 ------ N [User_Tenant_Role] N ------ 1 [User]
   |
   +-- 1 ------ N [ProviderCredential] (AES-256-GCM encrypted)
   |
   +-- 1 ------ N [Order] 1 ------ N [OrderItem]
   |                 |
   |                 +-- 1 ------ 1 [Payment]
   |                 |   (Provider: MP, Status: Pending/Paid/Refunded)
   |                 |
   |                 +-- 1 ------ N [Shipment]
   |                 |   (Provider: Andreani, Status: LabelCreated/InTransit/Delivered)
   |                 |
   |                 +-- 1 ------ 1 [Invoice]
   |                     (Provider: AFIP, CAE, Vto CAE, PDF URL)
   |
   +-- 1 ------ N [WebhookEvent]
   |   (Idempotency key, retry count, status)
   |
   +-- 1 ------ N [ShippingRule]
       (JSON conditions: weight, zip, provider priority)
```

## Key Interfaces

```typescript
interface IPaymentProvider {
  createPayment(preference: PaymentPreference): Promise<PaymentResult>;
  getPaymentStatus(paymentId: string): Promise<PaymentStatus>;
  refund(paymentId: string, amount?: number): Promise<RefundResult>;
}

interface IShippingProvider {
  quote(request: ShippingQuoteRequest): Promise<ShippingQuote[]>;
  createLabel(request: ShippingLabelRequest): Promise<ShippingLabel>;
  track(trackingNumber: string): Promise<TrackingEvent[]>;
}

interface IInvoiceProvider {
  authorize(credential: ProviderCredential): Promise<AuthToken>;
  createInvoice(order: Order): Promise<Invoice>;
  getPdf(invoice: Invoice): Promise<Buffer>;
}
```

## Infrastructure (AWS)

```
                    +---------+
                    | Route53 |
                    +----+----+
                         |
                    +----+----+            +-------------+
                    | CloudFront|---------->| WAF         |
                    +----+----+            +-------------+
                         |
                    +----+----+
                    | ALB     |
                    +----+----+
                         |
              +----------+----------+
              |                     |
        +-----+-----+        +-----+-----+
        | EKS (web)  |        | EKS (workers)|
        +-----+-----+        +-----+-----+
              |                     |
        +-----+-----+        +-----+-----+
        | RDS (PG)   |        | ElastiCache |
        +------------+        +------------+

        +------------+        +------------+
        | S3 (PDFs)  |        | EventBridge |
        +------------+        +------------+
```

## Idempotency Strategy

- Every transactional endpoint requires `Idempotency-Key` header
- Responses cached in Redis for 24 hours
- On duplicate key: return cached response
- On webhook receipt: GET provider API to verify before mutating DB
