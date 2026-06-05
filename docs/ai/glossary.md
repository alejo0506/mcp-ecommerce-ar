# Glossary

| Term | Definition |
|------|-----------|
| **AFIP** | Administración Federal de Ingresos Públicos. Argentine tax authority that regulates electronic invoicing (facturación electrónica) via WSAA and WSFEv1 SOAP web services. |
| **ARCA** | Agencia de Recaudación y Control Aduanero. New name for AFIP's collection and customs control functions. |
| **CAE** | Código de Autorización Electrónico. Code issued by AFIP that authorizes an electronic invoice. Must be included on every invoice. |
| **CAE Vto** | CAE expiration date. The date by which the authorized invoice must be delivered to the client. |
| **Checkout API** | Mercado Pago transparent checkout. Payment is processed on the merchant's site without redirecting to MP. |
| **Checkout Pro** | Mercado Pago hosted checkout. Customer is redirected to MP's page to complete payment. |
| **DLQ** | Dead Letter Queue. Queue for events that have exhausted all retry attempts, pending manual inspection. |
| **EKS** | Amazon Elastic Kubernetes Service. Managed Kubernetes for container orchestration. |
| **IDOR** | Insecure Direct Object Reference. Vulnerability where a user can access another tenant's data by modifying identifiers. |
| **Idempotency Key** | Unique identifier sent with transactional requests. The server caches the response and returns it for duplicate requests within TTL. |
| **MCP** | Model Context Protocol. Protocol for exposing tools, resources, and prompts to AI agents (Claude Desktop, Cursor, etc.). |
| **Mercado Pago** | Leading payment gateway in Latin America. Provides Checkout Pro, Checkout API, and recurring payment solutions. |
| **Multi-Tenant** | Architecture where a single software instance serves multiple organizations (tenants). This project uses logical isolation (tenant_id column). |
| **Provider Abstraction Layer** | Core design pattern: a set of TypeScript interfaces (IPaymentProvider, IShippingProvider, IInvoiceProvider) that each provider implements. |
| **RBAC** | Role-Based Access Control. User roles: OWNER, DEVELOPER, BILLING, SUPPORT. |
| **Smart Router** | Rule-based shipping engine that evaluates tenant-configured conditions to select the optimal carrier. |
| **SOAP** | Simple Object Access Protocol. Legacy XML-based web service protocol used by AFIP. |
| **TA / Ticket de Acceso** | Access ticket for AFIP web services. Short-lived token that must be periodically renewed via WSAA. |
| **Tenant** | An isolated organizational unit within the platform. Contains its own users, credentials, orders, and configuration. |
| **Webhook** | HTTP callback that notifies a tenant's registered URL when an event occurs (payment received, shipment status change). |
| **WSAA** | Web Service de Autenticación y Autorización. AFIP's authentication web service that issues the Ticket de Acceso. |
| **WSFEv1** | Web Service de Facturación Electrónica v1. AFIP's web service for issuing electronic invoices. |
