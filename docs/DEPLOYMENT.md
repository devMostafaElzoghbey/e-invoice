# 🚀 Deployment Guide

## 1. Overview

The Egypt E-Invoice System is containerized with Docker and supports multiple deployment strategies from single-server Docker Compose to orchestrated Kubernetes clusters.

## 2. Docker Configuration

### 2.1 Production Dockerfile

```dockerfile
# ---- Dependencies ----
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --only=production && npm cache clean --force

# ---- Build ----
FROM node:20-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npx prisma generate
RUN npm run build

# ---- Production ----
FROM node:20-alpine AS production
RUN apk add --no-cache dumb-init
ENV NODE_ENV=production
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY --from=build /app/node_modules/.prisma ./node_modules/.prisma
COPY --from=build /app/prisma ./prisma
COPY --from=build /app/package.json ./

RUN addgroup -g 1001 -S appgroup && \
    adduser -S appuser -u 1001 -G appgroup
USER appuser

EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3000/api/v1/health || exit 1

ENTRYPOINT ["dumb-init", "--"]
CMD ["node", "dist/main.js"]
```

### 2.2 Docker Compose (Production)

```yaml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
    ports:
      - '3000:3000'
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://einvoice:${DB_PASSWORD}@postgres:5432/einvoice
      - REDIS_URL=redis://redis:6379
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: '1.0'
          memory: 512M

  worker:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
    command: ['node', 'dist/worker.js']
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://einvoice:${DB_PASSWORD}@postgres:5432/einvoice
      - REDIS_URL=redis://redis:6379
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped

  postgres:
    image: postgres:15-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: einvoice
      POSTGRES_USER: einvoice
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U einvoice']
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - redis_data:/data
    healthcheck:
      test: ['CMD', 'redis-cli', 'ping']
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - '80:80'
      - '443:443'
    volumes:
      - ./docker/nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./docker/nginx/ssl:/etc/nginx/ssl:ro
    depends_on:
      - app
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:
```

## 3. CI/CD Pipeline

### 3.1 GitHub Actions Workflow

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run format:check

  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15-alpine
        env:
          POSTGRES_DB: einvoice_test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npx prisma migrate deploy
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/einvoice_test
      - run: npm run test:cov
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/einvoice_test
          REDIS_URL: redis://localhost:6379
      - uses: codecov/codecov-action@v3

  build:
    needs: [lint, test]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:latest
            ghcr.io/${{ github.repository }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment: production
    steps:
      - name: Deploy to production
        run: |
          echo "Deploy step - configure based on hosting provider"
          # SSH deploy, Kubernetes apply, or cloud provider CLI
```

### 3.2 Branch Strategy

| Branch | Purpose | Deploys To |
|--------|---------|------------|
| `main` | Production-ready code | Production |
| `develop` | Integration branch | Staging |
| `feature/*` | Feature development | — |
| `hotfix/*` | Production fixes | Production (fast-track) |

## 4. Environment Variables

### 4.1 Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `NODE_ENV` | Runtime environment | `production` |
| `PORT` | Application port | `3000` |
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://user:pass@host:5432/db` |
| `REDIS_URL` | Redis connection string | `redis://host:6379` |
| `JWT_SECRET` | JWT signing secret (min 32 chars) | `your-super-secret-key-min-32-chars` |
| `JWT_REFRESH_SECRET` | Refresh token secret | `your-refresh-secret-key-min-32-chars` |
| `ENCRYPTION_KEY` | AES-256 key for sensitive data | `32-byte-hex-encoded-key` |

### 4.2 Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `JWT_EXPIRY` | Access token TTL | `15m` |
| `JWT_REFRESH_EXPIRY` | Refresh token TTL | `7d` |
| `LOG_LEVEL` | Pino log level | `info` |
| `CORS_ORIGINS` | Allowed CORS origins | `*` |
| `RATE_LIMIT_MAX` | Max requests per window | `100` |
| `RATE_LIMIT_WINDOW` | Rate limit window (ms) | `60000` |
| `BULL_REDIS_PREFIX` | BullMQ key prefix | `einvoice` |
| `SMTP_HOST` | Email server host | — |
| `SMTP_PORT` | Email server port | `587` |
| `SMTP_USER` | Email username | — |
| `SMTP_PASS` | Email password | — |
| `SMTP_FROM` | Default from address | `noreply@einvoice.example.com` |
| `SENTRY_DSN` | Sentry error tracking DSN | — |

### 4.3 `.env.example`

```bash
# Application
NODE_ENV=development
PORT=3000

# Database
DATABASE_URL=postgresql://einvoice:einvoice_dev@localhost:5432/einvoice_dev

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=change-this-to-a-secure-random-string-min-32
JWT_REFRESH_SECRET=change-this-to-another-secure-random-string
JWT_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# Encryption
ENCRYPTION_KEY=0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef

# Logging
LOG_LEVEL=debug

# CORS
CORS_ORIGINS=http://localhost:3001,http://localhost:5173

# Rate Limiting
RATE_LIMIT_MAX=100
RATE_LIMIT_WINDOW=60000

# Email (optional for dev)
# SMTP_HOST=smtp.mailtrap.io
# SMTP_PORT=587
# SMTP_USER=
# SMTP_PASS=
# SMTP_FROM=noreply@einvoice.dev

# Sentry (optional)
# SENTRY_DSN=
```

## 5. Database Migrations

### 5.1 Development

```bash
# Create a new migration
npx prisma migrate dev --name descriptive_name

# Apply pending migrations
npx prisma migrate dev

# Reset database (drops all data)
npx prisma migrate reset

# Generate Prisma client
npx prisma generate
```

### 5.2 Production

```bash
# Apply migrations (non-interactive, no data loss)
npx prisma migrate deploy

# Check migration status
npx prisma migrate status
```

### 5.3 Migration Best Practices

- Always review generated SQL before applying
- Test migrations against a copy of production data
- Use `prisma migrate diff` to preview changes
- Never edit applied migrations
- Include rollback scripts for complex migrations

## 6. Monitoring & Observability

### 6.1 Health Checks

| Endpoint | Purpose |
|----------|---------|
| `GET /api/v1/health` | Basic liveness check |
| `GET /api/v1/health/detailed` | Full dependency check |

### 6.2 Metrics (Future)

- Prometheus metrics endpoint at `/metrics`
- Key metrics: request rate, latency, error rate, queue depth
- Grafana dashboards for visualization

### 6.3 Logging

- Structured JSON logs via Pino
- Log aggregation via ELK stack or CloudWatch
- Request correlation IDs for tracing

### 6.4 Error Tracking

- Sentry integration for error reporting
- Source maps uploaded during CI/CD build
- Alert rules for critical errors

## 7. Backup Strategy

### 7.1 Database Backups

| Type | Frequency | Retention | Method |
|------|-----------|-----------|--------|
| Full backup | Daily at 02:00 UTC | 30 days | pg_dump |
| WAL archiving | Continuous | 7 days | pg_basebackup + WAL |
| Point-in-time | On demand | — | WAL replay |

### 7.2 Backup Script

```bash
#!/bin/bash
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR=/backups/postgres
FILENAME="einvoice_${TIMESTAMP}.sql.gz"

pg_dump -h localhost -U einvoice -d einvoice | gzip > "${BACKUP_DIR}/${FILENAME}"

# Upload to S3/object storage
aws s3 cp "${BACKUP_DIR}/${FILENAME}" "s3://einvoice-backups/daily/${FILENAME}"

# Clean up local backups older than 7 days
find ${BACKUP_DIR} -name "*.sql.gz" -mtime +7 -delete
```

## 8. SSL/TLS Configuration

### 8.1 Let's Encrypt with Certbot

```bash
# Initial certificate
certbot certonly --webroot -w /var/www/certbot \
  -d api.einvoice.example.com \
  --email admin@example.com \
  --agree-tos

# Auto-renewal (cron)
0 0 1 * * certbot renew --quiet --post-hook "nginx -s reload"
```

### 8.2 Nginx SSL Configuration

```nginx
server {
    listen 443 ssl http2;
    server_name api.einvoice.example.com;

    ssl_certificate /etc/letsencrypt/live/api.einvoice.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.einvoice.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://app:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 9. Scaling Considerations

### 9.1 Horizontal Scaling

- API servers: Scale via Docker replicas or Kubernetes HPA
- Workers: Scale independently based on queue depth
- Database: Read replicas for reporting queries
- Redis: Redis Cluster for high availability

### 9.2 Resource Recommendations

| Component | CPU | Memory | Storage |
|-----------|-----|--------|---------|
| API (per instance) | 1 vCPU | 512 MB | — |
| Worker (per instance) | 0.5 vCPU | 256 MB | — |
| PostgreSQL | 2 vCPU | 4 GB | 50 GB SSD |
| Redis | 1 vCPU | 1 GB | — |
| Nginx | 0.5 vCPU | 128 MB | — |
