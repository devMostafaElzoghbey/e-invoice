# 🏗️ Architecture

## 1. System Overview

The Egypt E-Invoice System follows a **modular monolith** architecture built on NestJS, designed for eventual decomposition into microservices if needed. The system emphasizes clean separation of concerns, testability, and scalability.

```mermaid
graph LR
    subgraph External
        CLIENT[API Clients]
        ETA[ETA Portal]
        SMTP[Email Service]
    end

    subgraph Edge
        NGINX[Nginx]
        RATE[Rate Limiter - Redis]
    end

    subgraph NestJS Application
        direction TB
        GW[Global Middleware]
        
        subgraph Modules
            AUTH_M[Auth]
            TENANT_M[Tenants]
            USER_M[Users]
            COMPANY_M[Companies]
            CUSTOMER_M[Customers]
            INVOICE_M[Invoices]
            ETA_M[ETA Integration]
            REPORT_M[Reports]
            ADMIN_M[Admin]
            HEALTH_M[Health]
        end
        
        subgraph Core
            PRISMA_S[Prisma Service]
            REDIS_S[Redis Service]
            BULL_S[BullMQ Service]
            LOGGER_S[Pino Logger]
        end
    end

    subgraph Infrastructure
        PG[(PostgreSQL)]
        REDIS_DB[(Redis)]
        S3[(Object Storage)]
    end

    CLIENT --> NGINX --> GW
    GW --> Modules
    Modules --> Core
    PRISMA_S --> PG
    REDIS_S --> REDIS_DB
    BULL_S --> REDIS_DB
    ETA_M --> ETA
    AUTH_M --> SMTP
```

## 2. NestJS Modular Architecture

### 2.1 Module Organization

Each feature module follows a consistent internal structure:

```
src/invoices/
├── invoices.module.ts          # Module definition
├── invoices.controller.ts      # HTTP endpoints
├── invoices.service.ts         # Business logic
├── invoices.repository.ts      # Data access layer
├── dto/
│   ├── create-invoice.dto.ts   # Input validation
│   ├── update-invoice.dto.ts
│   └── invoice-response.dto.ts # Response shaping
├── entities/
│   └── invoice.entity.ts       # Domain entity
├── interfaces/
│   └── invoice.interface.ts    # Type definitions
├── guards/
│   └── invoice-owner.guard.ts  # Resource-level auth
├── processors/
│   └── invoice.processor.ts    # BullMQ job handlers
└── __tests__/
    ├── invoices.service.spec.ts
    └── invoices.controller.spec.ts
```

### 2.2 Module Dependency Graph

```mermaid
graph TD
    APP[AppModule] --> AUTH[AuthModule]
    APP --> TENANT[TenantModule]
    APP --> USER[UserModule]
    APP --> COMPANY[CompanyModule]
    APP --> CUSTOMER[CustomerModule]
    APP --> INVOICE[InvoiceModule]
    APP --> ETA[ETAModule]
    APP --> REPORT[ReportModule]
    APP --> ADMIN[AdminModule]
    APP --> HEALTH[HealthModule]
    APP --> CONFIG[ConfigModule]
    APP --> PRISMA[PrismaModule]
    APP --> REDIS[RedisModule]
    APP --> BULL[BullModule]
    APP --> LOGGER[LoggerModule]

    AUTH --> USER
    AUTH --> TENANT
    AUTH --> PRISMA
    AUTH --> REDIS

    INVOICE --> COMPANY
    INVOICE --> CUSTOMER
    INVOICE --> ETA
    INVOICE --> PRISMA
    INVOICE --> BULL

    ETA --> PRISMA
    ETA --> BULL
    ETA --> REDIS

    REPORT --> INVOICE
    REPORT --> PRISMA
    REPORT --> BULL

    ADMIN --> TENANT
    ADMIN --> USER
    ADMIN --> PRISMA
```

## 3. Prisma ORM

### 3.1 Configuration

Prisma serves as the primary ORM with the following setup:

- **Schema Location**: `prisma/schema.prisma`
- **Migration Strategy**: Prisma Migrate for schema versioning
- **Client Generation**: Auto-generated type-safe client
- **Connection Pooling**: Configured via `DATABASE_URL` with PgBouncer in production

### 3.2 Multi-Tenant Middleware

```typescript
// Prisma middleware for automatic tenant scoping
prisma.$use(async (params, next) => {
  const tenantId = cls.get('tenantId');
  
  if (tenantId && TENANT_SCOPED_MODELS.includes(params.model)) {
    // Inject tenantId into all queries
    if (params.action === 'findMany' || params.action === 'findFirst') {
      params.args.where = { ...params.args.where, tenantId };
    }
    if (params.action === 'create') {
      params.args.data = { ...params.args.data, tenantId };
    }
  }
  
  return next(params);
});
```

### 3.3 Soft Deletes

All primary entities use soft deletes via a `deletedAt` timestamp field, implemented through Prisma middleware.

## 4. Redis Cache Strategy

### 4.1 Cache Layers

| Layer | TTL | Use Case |
|-------|-----|----------|
| **Session Cache** | 15 min | JWT token blacklist, active sessions |
| **Entity Cache** | 5 min | Frequently accessed companies, customers |
| **Query Cache** | 2 min | Invoice list queries, report data |
| **Config Cache** | 30 min | Tenant settings, ETA credentials |
| **Rate Limit** | 1 min | API rate limiting counters |

### 4.2 Cache Key Naming Convention

```
{service}:{tenantId}:{entity}:{identifier}

Examples:
  auth:session:{sessionId}
  company:t_abc123:detail:c_xyz789
  invoice:t_abc123:list:page_1_size_20
  config:t_abc123:eta_settings
  rate:api_key:{keyHash}:minute
```

### 4.3 Cache Invalidation

- **Write-through**: Cache updated on entity mutations
- **Event-driven**: Cache invalidated via NestJS event emitter on related changes
- **TTL-based**: Automatic expiry as fallback

## 5. BullMQ Queue Architecture

### 5.1 Queue Definitions

| Queue | Concurrency | Purpose |
|-------|-------------|---------|
| `eta-submission` | 5 | Submit signed documents to ETA |
| `eta-status-check` | 3 | Poll ETA for document status updates |
| `report-generation` | 2 | Generate PDF/Excel reports |
| `notification` | 10 | Send email/webhook notifications |
| `audit-log` | 5 | Async audit log writing |
| `cleanup` | 1 | Scheduled data cleanup tasks |

### 5.2 Job Flow: ETA Submission

```mermaid
sequenceDiagram
    participant API as Invoice API
    participant Q as BullMQ Queue
    participant W as Worker
    participant SIGN as Signing Service
    participant ETA as ETA API
    participant DB as PostgreSQL

    API->>DB: Save invoice as Validated
    API->>Q: Add to eta-submission queue
    Q->>W: Process job
    W->>DB: Fetch invoice data
    W->>SIGN: Sign document
    SIGN-->>W: Signed payload
    W->>ETA: Submit to ETA API
    
    alt Success
        ETA-->>W: Submission UUID
        W->>DB: Update status to Submitted
        W->>Q: Schedule status check in 30s
    else Failure
        ETA-->>W: Error response
        W->>DB: Log error, increment retry
        W->>Q: Retry with exponential backoff
    end
```

### 5.3 Retry Strategy

```typescript
{
  attempts: 5,
  backoff: {
    type: 'exponential',
    delay: 5000,  // 5s, 10s, 20s, 40s, 80s
  },
  removeOnComplete: { count: 1000 },
  removeOnFail: { count: 5000 },
}
```

## 6. Authentication & Authorization

### 6.1 JWT Strategy

```mermaid
sequenceDiagram
    participant C as Client
    participant API as NestJS API
    participant REDIS as Redis
    participant DB as PostgreSQL

    C->>API: POST /auth/login - email + password
    API->>DB: Validate credentials
    DB-->>API: User record
    API->>API: Generate JWT access + refresh tokens
    API->>REDIS: Store refresh token hash
    API-->>C: Access token + Refresh token

    Note over C,API: Subsequent requests
    C->>API: GET /invoices - Bearer token
    API->>API: Validate JWT signature + expiry
    API->>REDIS: Check token not blacklisted
    API-->>C: Response data

    Note over C,API: Token refresh
    C->>API: POST /auth/refresh - refresh token
    API->>REDIS: Validate refresh token
    API->>API: Generate new access token
    API-->>C: New access token
```

### 6.2 RBAC Implementation

Authorization uses NestJS guards with a decorator-based approach:

```typescript
@Controller('invoices')
@UseGuards(JwtAuthGuard, RolesGuard, TenantGuard)
export class InvoicesController {
  
  @Post()
  @Roles(Role.TENANT_ADMIN, Role.ACCOUNTANT)
  @Permissions(Permission.CREATE_INVOICE)
  create(@Body() dto: CreateInvoiceDto) { ... }
  
  @Get()
  @Roles(Role.TENANT_ADMIN, Role.ACCOUNTANT, Role.VIEWER)
  @Permissions(Permission.VIEW_INVOICES)
  findAll(@Query() query: InvoiceQueryDto) { ... }
}
```

### 6.3 API Key Authentication

For third-party integrations, API keys provide an alternative to JWT:

- Keys are generated as `prefix_randomBytes(32)` format
- Only the hash is stored in the database
- Keys are scoped to specific permissions
- Rate limits are applied per key

## 7. Swagger / OpenAPI

### 7.1 Configuration

- Auto-generated from NestJS decorators and DTOs
- Available at `/api/docs` in development and staging
- Versioned API documentation (v1)
- JWT Bearer authentication in Swagger UI
- Request/response examples for all endpoints

### 7.2 DTO Documentation

```typescript
@ApiProperty({
  description: 'Invoice internal reference number',
  example: 'INV-2024-0001',
  pattern: '^INV-\\d{4}-\\d{4,}$',
})
@IsString()
@Matches(/^INV-\d{4}-\d{4,}$/)
internalId: string;
```

## 8. Testing Strategy (Vitest)

### 8.1 Test Pyramid

| Level | Tool | Coverage Target | Scope |
|-------|------|----------------|-------|
| **Unit** | Vitest | 80%+ | Services, utilities, validators |
| **Integration** | Vitest + Supertest | 70%+ | API endpoints, database queries |
| **E2E** | Vitest + Supertest | Key flows | Full request lifecycle |

### 8.2 Test Configuration

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    globals: true,
    root: './',
    include: ['**/*.spec.ts', '**/*.test.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'lcov', 'html'],
      exclude: ['node_modules', 'dist', 'test/fixtures'],
    },
    setupFiles: ['./test/setup.ts'],
  },
});
```

### 8.3 Test Database

Integration tests use a dedicated PostgreSQL database with:
- Automatic migration before test suite
- Transaction rollback between tests
- Factory functions for test data generation

## 9. Docker Architecture

### 9.1 Container Topology

```mermaid
graph TB
    subgraph Docker Compose
        APP[app - NestJS API :3000]
        WORKER[worker - BullMQ Workers]
        PG[postgres - PostgreSQL :5432]
        REDIS[redis - Redis :6379]
        NGINX[nginx - Reverse Proxy :80/:443]
        ADMINER[adminer - DB Admin :8080]
        BULL_BOARD[bull-board - Queue Monitor :3001]
    end

    NGINX --> APP
    APP --> PG
    APP --> REDIS
    WORKER --> PG
    WORKER --> REDIS
    ADMINER --> PG
    BULL_BOARD --> REDIS
```

### 9.2 Multi-Stage Dockerfile

```dockerfile
# Stage 1: Dependencies
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Stage 2: Build
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npx prisma generate
RUN npm run build

# Stage 3: Production
FROM node:20-alpine AS production
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY --from=build /app/prisma ./prisma
COPY --from=build /app/package.json ./
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

## 10. Pino Logging

### 10.1 Log Configuration

```typescript
{
  pinoHttp: {
    level: process.env.LOG_LEVEL || 'info',
    transport: process.env.NODE_ENV === 'development'
      ? { target: 'pino-pretty', options: { colorize: true } }
      : undefined,
    redact: ['req.headers.authorization', 'req.body.password'],
    serializers: {
      req: (req) => ({
        method: req.method,
        url: req.url,
        tenantId: req.tenantId,
      }),
    },
  },
}
```

### 10.2 Log Levels

| Level | Usage |
|-------|-------|
| `fatal` | Application crash, unrecoverable errors |
| `error` | Failed operations, ETA submission failures |
| `warn` | Deprecation notices, retry attempts |
| `info` | Request/response, business events |
| `debug` | Detailed flow information |
| `trace` | Very detailed debugging (dev only) |

### 10.3 Structured Log Format

```json
{
  "level": "info",
  "time": "2024-01-15T10:30:00.000Z",
  "pid": 1,
  "hostname": "app-pod-abc123",
  "tenantId": "t_abc123",
  "userId": "u_xyz789",
  "requestId": "req_def456",
  "msg": "Invoice submitted to ETA",
  "invoiceId": "inv_ghi012",
  "etaSubmissionId": "sub_jkl345",
  "duration": 1250
}
```

## 11. Error Handling

### 11.1 Global Exception Filter

All exceptions are caught by a global filter that:
- Maps exceptions to appropriate HTTP status codes
- Formats error responses consistently
- Logs errors with full context
- Sanitizes sensitive information from responses

### 11.2 Error Response Format

```json
{
  "statusCode": 422,
  "error": "Unprocessable Entity",
  "message": "Invoice validation failed",
  "details": [
    {
      "field": "lines[0].unitValue.amountEGP",
      "message": "Amount must be a positive number"
    }
  ],
  "requestId": "req_abc123",
  "timestamp": "2024-01-15T10:30:00.000Z"
}
```

## 12. Configuration Management

### 12.1 Environment Variables

Configuration is managed through:
- `.env` files for local development
- Environment variables in production (Docker/K8s)
- NestJS `@nestjs/config` with Joi validation
- Type-safe configuration service

### 12.2 Configuration Validation

All required environment variables are validated at startup. The application fails fast with clear error messages if configuration is missing or invalid.
