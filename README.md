# 🇪🇬 Egypt E-Invoice System

> Enterprise-grade, multi-tenant SaaS platform for Egyptian Electronic Invoicing — fully compliant with the Egypt Tax Authority (ETA) e-invoicing mandate.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)](https://www.typescriptlang.org/)
[![NestJS](https://img.shields.io/badge/NestJS-10.x-red)](https://nestjs.com/)
[![Prisma](https://img.shields.io/badge/Prisma-5.x-2D3748)](https://www.prisma.io/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED)](https://www.docker.com/)

---

## 📋 Overview

The Egypt E-Invoice System is a production-ready platform that enables Egyptian businesses to:

- **Create & manage** electronic invoices, credit notes, and debit notes per ETA specifications
- **Digitally sign** documents using ETA-approved USB tokens (Egypt Trust / Microsoft CryptoAPI)
- **Submit** invoices to the Egypt Tax Authority (ETA) portal in real-time
- **Track** submission status, rejections, and cancellations
- **Generate** tax reports and analytics dashboards
- **Operate** as a multi-tenant SaaS serving multiple companies from a single deployment

## 🏗️ Architecture

```mermaid
graph TB
    subgraph Client Layer
        WEB[Web Dashboard - React/Next.js]
        API_CLIENT[API Consumers - Third Party]
        MOBILE[Mobile App - Future]
    end

    subgraph API Gateway
        NGINX[Nginx Reverse Proxy]
        RATE[Rate Limiter]
    end

    subgraph Application Layer - NestJS
        AUTH[Auth Module - JWT + RBAC]
        COMPANY[Company Module]
        CUSTOMER[Customer Module]
        INVOICE[Invoice Module]
        ETA_MOD[ETA Integration Module]
        REPORT[Reports Module]
        ADMIN[Admin Module]
        WEBHOOK[Webhook Module]
    end

    subgraph Background Processing
        BULL[BullMQ Workers]
        ETA_QUEUE[ETA Submission Queue]
        REPORT_QUEUE[Report Generation Queue]
        NOTIFY_QUEUE[Notification Queue]
    end

    subgraph Data Layer
        PG[(PostgreSQL 15)]
        REDIS[(Redis 7)]
        S3[Object Storage - S3/MinIO]
    end

    subgraph External Services
        ETA_API[Egypt Tax Authority API]
        SIGN[Digital Signing Service]
        EMAIL[Email Service - SMTP]
    end

    WEB --> NGINX
    API_CLIENT --> NGINX
    MOBILE --> NGINX
    NGINX --> RATE
    RATE --> AUTH

    AUTH --> COMPANY
    AUTH --> CUSTOMER
    AUTH --> INVOICE
    AUTH --> ETA_MOD
    AUTH --> REPORT
    AUTH --> ADMIN

    INVOICE --> ETA_QUEUE
    ETA_QUEUE --> BULL
    BULL --> ETA_MOD
    ETA_MOD --> SIGN
    ETA_MOD --> ETA_API

    REPORT --> REPORT_QUEUE
    REPORT_QUEUE --> BULL

    COMPANY --> PG
    CUSTOMER --> PG
    INVOICE --> PG
    AUTH --> PG
    AUTH --> REDIS
    BULL --> REDIS
    ETA_MOD --> PG
```

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Runtime** | Node.js 20 LTS | JavaScript runtime |
| **Language** | TypeScript 5.x | Type-safe development |
| **Framework** | NestJS 10.x | Modular, enterprise backend framework |
| **ORM** | Prisma 5.x | Type-safe database access & migrations |
| **Database** | PostgreSQL 15 | Primary relational data store |
| **Cache** | Redis 7 | Caching, sessions, rate limiting |
| **Queue** | BullMQ | Background job processing |
| **Auth** | JWT + Passport | Authentication & authorization |
| **Validation** | class-validator / Zod | Request validation |
| **API Docs** | Swagger / OpenAPI 3.0 | Auto-generated API documentation |
| **Testing** | Vitest + Supertest | Unit & integration testing |
| **Logging** | Pino | Structured JSON logging |
| **Containerization** | Docker + Docker Compose | Development & production containers |
| **CI/CD** | GitHub Actions | Automated testing & deployment |

## 📁 Project Structure

```
e-invoice/
├── src/
│   ├── main.ts                    # Application entry point
│   ├── app.module.ts              # Root module
│   ├── common/                    # Shared utilities, guards, pipes, filters
│   │   ├── decorators/
│   │   ├── filters/
│   │   ├── guards/
│   │   ├── interceptors/
│   │   ├── pipes/
│   │   └── utils/
│   ├── config/                    # Configuration module
│   ├── auth/                      # Authentication & authorization
│   ├── tenants/                   # Multi-tenant management
│   ├── users/                     # User management
│   ├── companies/                 # Company/branch management
│   ├── customers/                 # Customer management
│   ├── invoices/                  # Invoice CRUD & lifecycle
│   ├── eta/                       # ETA integration & signing
│   ├── reports/                   # Reporting & analytics
│   ├── webhooks/                  # Webhook notifications
│   ├── admin/                     # System administration
│   └── health/                    # Health checks
├── prisma/
│   ├── schema.prisma              # Database schema
│   ├── migrations/                # Database migrations
│   └── seed.ts                    # Seed data
├── test/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/                          # Project documentation
├── docker/                        # Docker configurations
├── .github/                       # GitHub templates & workflows
└── scripts/                       # Utility scripts
```

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/devMostafaElzoghbey/e-invoice.git
cd e-invoice

# Use correct Node.js version
nvm use

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env

# Start infrastructure (PostgreSQL, Redis)
docker compose up -d postgres redis

# Run database migrations
npx prisma migrate dev

# Seed the database
npx prisma db seed

# Start development server
npm run start:dev
```

The API will be available at `http://localhost:3000` with Swagger docs at `http://localhost:3000/api/docs`.

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [Project Spec](docs/PROJECT_SPEC.md) | ETA compliance, tax types, document types, multi-tenant design |
| [Architecture](docs/ARCHITECTURE.md) | System architecture, modules, patterns |
| [Database Schema](docs/DATABASE_SCHEMA.md) | Complete database design with ER diagrams |
| [API Specification](docs/API_SPEC.md) | REST API endpoints and contracts |
| [ETA Integration](docs/ETA_INTEGRATION.md) | Egypt Tax Authority API integration guide |
| [Deployment](docs/DEPLOYMENT.md) | Docker, CI/CD, environment configuration |
| [Monetization](docs/MONETIZATION.md) | SaaS pricing tiers and billing |
| [Roadmap](docs/ROADMAP.md) | Development phases and milestones |
| [Development Guide](docs/DEVELOPMENT_GUIDE.md) | Setup, conventions, and testing |

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](.github/CONTRIBUTING.md) for details.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

**Built with ❤️ for the Egyptian business community**
