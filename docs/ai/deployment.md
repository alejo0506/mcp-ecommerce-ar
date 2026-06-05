# Deployment

## Local Development (Docker Compose)

### Services

```yaml
services:
  api:
    build:
      context: .
      target: development
    ports:
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://postgres:postgres@db:5432/mcp_ecommerce
      - REDIS_URL=redis://redis:6379
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started

  mcp-server:
    build:
      context: .
      target: development
    command: node dist/mcp/server.js
    ports:
      - "3100:3100"
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://postgres:postgres@db:5432/mcp_ecommerce
      - REDIS_URL=redis://redis:6379
    depends_on:
      - api

  worker:
    build:
      context: .
      target: development
    command: node dist/workers/invoice-worker.js
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://postgres:postgres@db:5432/mcp_ecommerce
      - REDIS_URL=redis://redis:6379
    depends_on:
      - api

  db:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: mcp_ecommerce
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  pgdata:
```

### Environment Variables (`.env`)

```bash
# App
NODE_ENV=development
PORT=3000
MCP_PORT=3100
LOG_LEVEL=debug

# Database
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/mcp_ecommerce

# Redis
REDIS_URL=redis://localhost:6379

# Encryption
ENCRYPTION_KEY=dev-key-do-not-use-in-production
KMS_KEY_ID=

# Providers
MERCADO_PAGO_ACCESS_TOKEN=test_xxx
ANDREANI_API_KEY=test_xxx
OCA_API_KEY=test_xxx
CORREO_ARGENTINO_API_KEY=test_xxx

# AFIP
AFIP_CERT_PATH=./certs/test/
AFIP_CERT_PASSWORD=

# AWS (prod only)
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
```

### Commands

```bash
# Start all services
docker compose up

# Start specific service
docker compose up api

# Run migrations
docker compose exec api npm run migration:run

# Run seeds
docker compose exec api npm run seed

# View logs
docker compose logs -f api

# Run tests
docker compose exec api npm test

# Rebuild
docker compose build --no-cache api
```

---

## Dockerfile Structure

```dockerfile
# Multi-stage build
FROM node:20-alpine AS base
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM base AS development
RUN npm ci
COPY . .
RUN npm run build
CMD ["node", "dist/main.js"]

FROM base AS production
COPY --from=development /app/dist ./dist
COPY --from=development /app/node_modules ./node_modules
CMD ["node", "dist/main.js"]
```

---

## Makefile

```makefile
.PHONY: up down build test lint typecheck migrate seed

up:
	docker compose up -d

down:
	docker compose down

build:
	docker compose build

test:
	docker compose exec api npm test

lint:
	docker compose exec api npm run lint

typecheck:
	docker compose exec api npm run typecheck

migrate:
	docker compose exec api npm run migration:run

seed:
	docker compose exec api npm run seed

logs:
	docker compose logs -f
```

---

## Production (AWS EKS)

When scaling beyond the MVP, migrate to:

| Component | AWS Service |
|-----------|-------------|
| Compute | EKS (Kubernetes) with separate node groups for web and workers |
| Database | RDS PostgreSQL (Multi-AZ for production) |
| Cache | ElastiCache Redis (Cluster mode) |
| Storage | S3 (PDF invoices, logs) |
| Messaging | Amazon EventBridge |
| CDN | CloudFront |
| WAF | AWS WAF (rate limiting, IP filtering) |
| Secrets | AWS Secrets Manager / KMS |
| CI/CD | GitHub Actions -> Docker Build -> ECR -> Helm -> EKS |

### Helm Chart Structure

```
deploy/
├── Chart.yaml
├── values/
│   ├── development.yaml
│   ├── staging.yaml
│   └── production.yaml
└── templates/
    ├── api-deployment.yaml
    ├── api-service.yaml
    ├── mcp-deployment.yaml
    ├── worker-deployment.yaml
    ├── ingress.yaml
    ├── configmap.yaml
    └── secrets.yaml
```
