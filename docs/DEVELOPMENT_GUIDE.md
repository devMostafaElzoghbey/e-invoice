# 🛠️ Development Guide

## 1. Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| **Node.js** | 20.x LTS | Runtime |
| **npm** | 10.x | Package manager |
| **Docker** | 24.x+ | Container runtime |
| **Docker Compose** | 2.x+ | Multi-container orchestration |
| **Git** | 2.x+ | Version control |
| **nvm** | Latest | Node version management (recommended) |

## 2. Initial Setup

### 2.1 Clone & Install

```bash
# Clone the repository
git clone https://github.com/devMostafaElzoghbey/e-invoice.git
cd e-invoice

# Use the correct Node.js version
nvm install
nvm use

# Install dependencies
npm install

# Copy environment file
cp .env.example .env
```

### 2.2 Start Infrastructure

```bash
# Start PostgreSQL and Redis
docker compose up -d postgres redis

# Verify services are running
docker compose ps
```

### 2.3 Database Setup

```bash
# Run migrations
npx prisma migrate dev

# Seed the database
npx prisma db seed

# Open Prisma Studio (optional - database GUI)
npx prisma studio
```

### 2.4 Start Development Server

```bash
# Start in watch mode
npm run start:dev

# The API is available at http://localhost:3000
# Swagger docs at http://localhost:3000/api/docs
```

## 3. Available Scripts

| Script | Description |
|--------|-------------|
| `npm run start:dev` | Start development server with hot reload |
| `npm run start:debug` | Start with debugger attached |
| `npm run build` | Build for production |
| `npm run start:prod` | Start production build |
| `npm run test` | Run unit tests |
| `npm run test:watch` | Run tests in watch mode |
| `npm run test:cov` | Run tests with coverage report |
| `npm run test:e2e` | Run end-to-end tests |
| `npm run lint` | Run ESLint |
| `npm run lint:fix` | Fix ESLint issues |
| `npm run format` | Format code with Prettier |
| `npm run format:check` | Check formatting |
| `npm run prisma:generate` | Generate Prisma client |
| `npm run prisma:migrate` | Run database migrations |
| `npm run prisma:studio` | Open Prisma Studio |
| `npm run prisma:seed` | Seed the database |
| `npm run docker:up` | Start all Docker services |
| `npm run docker:down` | Stop all Docker services |

## 4. Project Conventions

### 4.1 Code Style

- **Language**: TypeScript strict mode
- **Formatter**: Prettier (auto-format on save)
- **Linter**: ESLint with `@typescript-eslint`
- **Style Guide**: NestJS official conventions

### 4.2 File Naming

| Type | Convention | Example |
|------|-----------|---------|
| Module | `kebab-case.module.ts` | `invoices.module.ts` |
| Controller | `kebab-case.controller.ts` | `invoices.controller.ts` |
| Service | `kebab-case.service.ts` | `invoices.service.ts` |
| Repository | `kebab-case.repository.ts` | `invoices.repository.ts` |
| DTO | `kebab-case.dto.ts` | `create-invoice.dto.ts` |
| Entity | `kebab-case.entity.ts` | `invoice.entity.ts` |
| Interface | `kebab-case.interface.ts` | `invoice.interface.ts` |
| Guard | `kebab-case.guard.ts` | `roles.guard.ts` |
| Decorator | `kebab-case.decorator.ts` | `current-user.decorator.ts` |
| Test | `kebab-case.spec.ts` | `invoices.service.spec.ts` |
| E2E Test | `kebab-case.e2e-spec.ts` | `invoices.e2e-spec.ts` |

### 4.3 Directory Structure

```
src/
├── {module-name}/
│   ├── __tests__/              # Tests co-located with module
│   │   ├── {name}.service.spec.ts
│   │   └── {name}.controller.spec.ts
│   ├── dto/                    # Data Transfer Objects
│   ├── entities/               # Domain entities
│   ├── interfaces/             # TypeScript interfaces
│   ├── guards/                 # Module-specific guards
│   ├── processors/             # BullMQ job processors
│   ├── {name}.module.ts
│   ├── {name}.controller.ts
│   ├── {name}.service.ts
│   └── {name}.repository.ts
```

### 4.4 Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Code style (formatting, semicolons) |
| `refactor` | Code refactoring |
| `perf` | Performance improvement |
| `test` | Adding or updating tests |
| `build` | Build system or dependencies |
| `ci` | CI/CD configuration |
| `chore` | Maintenance tasks |

**Examples:**
```
feat(invoices): add bulk submission endpoint
fix(eta): handle token refresh race condition
docs(api): update Swagger examples for invoice creation
test(auth): add integration tests for JWT refresh flow
```

### 4.5 Branch Naming

```
feature/INV-123-add-bulk-submission
fix/INV-456-eta-token-refresh
docs/update-api-spec
chore/upgrade-nestjs-10
```

## 5. Testing

### 5.1 Test Structure

```
test/
├── setup.ts                    # Global test setup
├── factories/                  # Test data factories
│   ├── tenant.factory.ts
│   ├── user.factory.ts
│   ├── invoice.factory.ts
│   └── index.ts
├── helpers/                    # Test utilities
│   ├── database.helper.ts
│   ├── auth.helper.ts
│   └── index.ts
└── e2e/                        # End-to-end tests
    ├── auth.e2e-spec.ts
    ├── invoices.e2e-spec.ts
    └── eta.e2e-spec.ts
```

### 5.2 Writing Unit Tests

```typescript
// src/invoices/__tests__/invoices.service.spec.ts
import { describe, it, expect, beforeEach, vi } from 'vitest';
import { InvoicesService } from '../invoices.service';

describe('InvoicesService', () => {
  let service: InvoicesService;
  let mockRepository: any;

  beforeEach(() => {
    mockRepository = {
      create: vi.fn(),
      findMany: vi.fn(),
      findById: vi.fn(),
    };
    service = new InvoicesService(mockRepository);
  });

  describe('create', () => {
    it('should create an invoice with calculated totals', async () => {
      const dto = {
        companyId: 'c_123',
        customerId: 'cust_456',
        lines: [
          { quantity: 10, unitValue: 100, taxes: [{ taxType: 'T1', subType: 'V001', rate: 14 }] }
        ],
      };

      mockRepository.create.mockResolvedValue({ id: 'inv_789', ...dto });

      const result = await service.create(dto, 'u_user1', 't_tenant1');

      expect(result).toBeDefined();
      expect(mockRepository.create).toHaveBeenCalledOnce();
    });
  });
});
```

### 5.3 Writing Integration Tests

```typescript
// test/e2e/invoices.e2e-spec.ts
import { describe, it, expect, beforeAll, afterAll } from 'vitest';
import { INestApplication } from '@nestjs/common';
import request from 'supertest';
import { createTestApp, cleanupDatabase } from '../helpers';

describe('Invoices API (e2e)', () => {
  let app: INestApplication;
  let authToken: string;

  beforeAll(async () => {
    app = await createTestApp();
    authToken = await getTestToken(app);
  });

  afterAll(async () => {
    await cleanupDatabase();
    await app.close();
  });

  describe('POST /api/v1/invoices', () => {
    it('should create a new invoice', async () => {
      const response = await request(app.getHttpServer())
        .post('/api/v1/invoices')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          companyId: 'c_test',
          customerId: 'cust_test',
          documentType: 'I',
          // ... full invoice payload
        })
        .expect(201);

      expect(response.body.success).toBe(true);
      expect(response.body.data.status).toBe('DRAFT');
    });
  });
});
```

### 5.4 Test Database

Integration tests use a separate database:

```bash
# .env.test
DATABASE_URL=postgresql://einvoice:einvoice_dev@localhost:5432/einvoice_test
```

The test setup automatically:
1. Creates the test database if it doesn't exist
2. Runs all migrations
3. Wraps each test in a transaction (rolled back after)

### 5.5 Coverage Requirements

| Module | Minimum Coverage |
|--------|-----------------|
| Services | 80% |
| Controllers | 70% |
| Guards | 90% |
| Utilities | 90% |
| Overall | 75% |

## 6. Debugging

### 6.1 VS Code Launch Configuration

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug NestJS",
      "type": "node",
      "request": "launch",
      "runtimeArgs": ["--nolazy", "-r", "ts-node/register"],
      "args": ["src/main.ts"],
      "sourceMaps": true,
      "cwd": "${workspaceRoot}",
      "protocol": "inspector"
    },
    {
      "name": "Debug Tests",
      "type": "node",
      "request": "launch",
      "program": "${workspaceRoot}/node_modules/.bin/vitest",
      "args": ["run", "--reporter=verbose"],
      "sourceMaps": true,
      "cwd": "${workspaceRoot}"
    }
  ]
}
```

### 6.2 Prisma Query Logging

Enable query logging in development:

```typescript
// prisma service
const prisma = new PrismaClient({
  log: [
    { level: 'query', emit: 'event' },
    { level: 'error', emit: 'stdout' },
    { level: 'warn', emit: 'stdout' },
  ],
});
```

### 6.3 Redis Monitoring

```bash
# Monitor all Redis commands in real-time
docker compose exec redis redis-cli monitor

# Check Redis keys
docker compose exec redis redis-cli keys "einvoice:*"
```

## 7. Common Tasks

### 7.1 Adding a New Module

```bash
# 1. Generate module scaffolding
nest generate module modules/feature-name
nest generate controller modules/feature-name
nest generate service modules/feature-name

# 2. Create supporting files
mkdir -p src/modules/feature-name/{dto,entities,interfaces,guards,__tests__}

# 3. Register in AppModule (if not auto-registered)

# 4. Add Prisma model (if needed)
# Edit prisma/schema.prisma, then:
npx prisma migrate dev --name add_feature_name
```

### 7.2 Adding a New API Endpoint

1. Define the DTO in `dto/` with class-validator decorators
2. Add Swagger decorators (`@ApiProperty`, `@ApiOperation`)
3. Implement the controller method
4. Implement the service logic
5. Write unit tests
6. Write integration test
7. Update API documentation if needed

### 7.3 Adding a New BullMQ Job

1. Define the job interface in `interfaces/`
2. Create the processor in `processors/`
3. Register the processor in the module
4. Add the job to the appropriate queue from the service
5. Write tests for the processor

## 8. Environment-Specific Notes

### 8.1 macOS

```bash
# Install prerequisites
brew install node@20 docker docker-compose
```

### 8.2 Linux (Ubuntu/Debian)

```bash
# Install Node.js via nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20

# Install Docker
sudo apt-get update
sudo apt-get install docker.io docker-compose-plugin
```

### 8.3 Windows

- Use WSL2 with Ubuntu for the best experience
- Install Docker Desktop with WSL2 backend
- Use VS Code with Remote - WSL extension

## 9. Troubleshooting

| Issue | Solution |
|-------|----------|
| Prisma client out of date | Run `npx prisma generate` |
| Migration conflicts | Run `npx prisma migrate reset` (dev only) |
| Port 3000 in use | Kill the process: `lsof -ti:3000 \| xargs kill` |
| Docker containers won't start | Check logs: `docker compose logs -f` |
| Redis connection refused | Ensure Redis is running: `docker compose up -d redis` |
| TypeScript compilation errors | Run `npm run build` to see full error output |
| Test database not found | Run `npx prisma migrate dev` with test DATABASE_URL |
