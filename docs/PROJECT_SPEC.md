# 📋 Project Specification

## 1. Executive Summary

The Egypt E-Invoice System is a multi-tenant SaaS platform designed to help Egyptian businesses comply with the Egypt Tax Authority (ETA) electronic invoicing mandate. The system handles the complete invoice lifecycle — from creation and digital signing to submission and status tracking — while providing a robust API for third-party integrations.

## 2. ETA Compliance Requirements

### 2.1 Legal Background

The Egyptian Tax Authority (ETA) mandated electronic invoicing for all registered taxpayers through a phased rollout:

- **Phase 1** (November 2020): Large taxpayers in the Cairo tax center
- **Phase 2** (February 2021): Expanded to additional large taxpayers
- **Phase 3–8** (2021–2023): Progressive rollout to all registered businesses
- **Phase 9+** (2023–present): Universal mandate including B2C receipts

### 2.2 ETA Technical Requirements

| Requirement | Details |
|-------------|---------|
| **API Version** | ETA SDK v1.0+ / REST API |
| **Document Format** | JSON-based structured documents |
| **Digital Signing** | Egyptian Trust Seal (USB Token) via CryptoAPI / PKCS#11 |
| **Submission** | Real-time via ETA API within 7 days of issuance |
| **UUID** | Each document must have a unique UUID |
| **Sequential Numbering** | Internal reference numbers must be sequential per issuer |
| **Hash Chain** | Documents are hash-chained for integrity |
| **Character Encoding** | UTF-8 |
| **Timezone** | UTC for all timestamps |

### 2.3 ETA Environments

| Environment | Base URL | Purpose |
|-------------|----------|---------|
| **Pre-production** | `https://api.preprod.invoicing.eta.gov.eg` | Testing & development |
| **Production** | `https://api.invoicing.eta.gov.eg` | Live submissions |
| **Identity Server (Pre-prod)** | `https://id.preprod.eta.gov.eg` | OAuth token (testing) |
| **Identity Server (Prod)** | `https://id.eta.gov.eg` | OAuth token (production) |

## 3. Document Types

### 3.1 Supported Document Types

| Code | Type | Description |
|------|------|-------------|
| `I` | **Invoice** | Standard tax invoice (B2B) |
| `C` | **Credit Note** | Adjustment reducing the original invoice amount |
| `D` | **Debit Note** | Adjustment increasing the original invoice amount |

### 3.2 Document Type Codes (ETA)

| typeCode | Description |
|----------|-------------|
| `i` | Tax Invoice |
| `c` | Credit Note |
| `d` | Debit Note |

### 3.3 Document Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Validated: Validate
    Validated --> Signed: Digital Sign
    Signed --> Submitted: Submit to ETA
    Submitted --> Valid: ETA Accepted
    Submitted --> Invalid: ETA Rejected
    Invalid --> Draft: Revise
    Valid --> Cancelled: Cancel Request
    Cancelled --> [*]
    Draft --> Deleted: Delete
    Deleted --> [*]
```

## 4. Tax Types

### 4.1 Tax Categories (ETA Codes)

| Code | Tax Type | Description |
|------|----------|-------------|
| `T1` | Value Added Tax | Standard VAT |
| `T2` | Table Tax - percentage | Percentage-based table tax |
| `T3` | Table Tax - fixed | Fixed amount table tax |
| `T4` | Withholding Tax (WHT) | Tax withheld at source |
| `T5` | Stamping Tax - percentage | Percentage-based stamp duty |
| `T6` | Stamping Tax - amount | Fixed amount stamp duty |
| `T7` | Entertainment Tax | Tax on entertainment services |
| `T8` | Resource Development Fee | Development surcharge |
| `T9` | Service Charges | Additional service charges |
| `T10` | Municipality Fee | Local municipality fees |
| `T11` | Medical Insurance Fee | Health insurance levy |
| `T12` | Other Fees | Miscellaneous fees |

### 4.2 Tax Sub-Types

Each tax type has specific sub-types defined by ETA. For example:

**T1 (VAT) Sub-Types:**

| Sub-Type | Rate | Description |
|----------|------|-------------|
| `V001` | 14% | Standard rate |
| `V002` | 0% | Zero-rated |
| `V003` | 14% | Exempted (no tax collected) |
| `V004` | 5% | Reduced rate (specific goods) |
| `V005` | 0% | Export |
| `V006` | 0% | Not subject to tax |
| `V007` | 0% | Exempted by special law |
| `V008` | 0% | Non-resident |
| `V009` | 14% | ETA goods and services |
| `V010` | 0% | Export to free zones |

### 4.3 Activity Codes

The system must support ETA-defined activity codes (GPC - Global Product Classification) for categorizing goods and services. These are hierarchical codes that classify items for tax purposes.

## 5. Multi-Tenant SaaS Architecture

### 5.1 Tenant Isolation Model

The system uses a **shared database, shared schema** approach with row-level tenant isolation:

```mermaid
graph TB
    subgraph SaaS Platform
        API[API Layer]
        
        subgraph Tenant Isolation
            TF[Tenant Filter Middleware]
            RLS[Row-Level Security]
        end
        
        subgraph Shared Infrastructure
            DB[(PostgreSQL - Shared)]
            CACHE[(Redis - Namespaced)]
            QUEUE[BullMQ - Prefixed]
        end
    end
    
    T1[Tenant A] --> API
    T2[Tenant B] --> API
    T3[Tenant C] --> API
    
    API --> TF
    TF --> RLS
    RLS --> DB
    TF --> CACHE
    TF --> QUEUE
```

### 5.2 Tenant Features

- **Data Isolation**: All queries are automatically scoped to the current tenant via Prisma middleware
- **Configuration**: Per-tenant settings for ETA credentials, branding, and preferences
- **Resource Limits**: Configurable limits on invoices, users, and API calls per plan
- **Subdomain Support**: Optional custom subdomain per tenant (e.g., `acme.einvoice.eg`)

### 5.3 Tenant Onboarding Flow

1. Admin creates tenant account
2. Tenant admin configures company details and ETA credentials
3. ETA credentials are validated against pre-production environment
4. Users are invited and roles assigned
5. Tenant begins creating and submitting invoices

## 6. User Roles & Permissions

### 6.1 Role Hierarchy

| Role | Scope | Description |
|------|-------|-------------|
| **Super Admin** | Platform | Full system access, tenant management |
| **Tenant Admin** | Tenant | Full tenant access, user management, billing |
| **Accountant** | Tenant | Create, edit, submit invoices; view reports |
| **Viewer** | Tenant | Read-only access to invoices and reports |
| **API User** | Tenant | Programmatic access via API keys |

### 6.2 Permission Matrix

| Permission | Super Admin | Tenant Admin | Accountant | Viewer | API User |
|------------|:-----------:|:------------:|:----------:|:------:|:--------:|
| Manage Tenants | ✅ | ❌ | ❌ | ❌ | ❌ |
| Manage Users | ✅ | ✅ | ❌ | ❌ | ❌ |
| Manage Company | ✅ | ✅ | ❌ | ❌ | ❌ |
| Create Invoice | ✅ | ✅ | ✅ | ❌ | ✅ |
| Edit Invoice | ✅ | ✅ | ✅ | ❌ | ✅ |
| Delete Draft | ✅ | ✅ | ✅ | ❌ | ❌ |
| Submit to ETA | ✅ | ✅ | ✅ | ❌ | ✅ |
| Cancel Invoice | ✅ | ✅ | ❌ | ❌ | ❌ |
| View Invoices | ✅ | ✅ | ✅ | ✅ | ✅ |
| View Reports | ✅ | ✅ | ✅ | ✅ | ✅ |
| Export Data | ✅ | ✅ | ✅ | ✅ | ✅ |
| Manage API Keys | ✅ | ✅ | ❌ | ❌ | ❌ |
| View Audit Logs | ✅ | ✅ | ❌ | ❌ | ❌ |
| Manage Billing | ✅ | ✅ | ❌ | ❌ | ❌ |

### 6.3 Authentication Methods

| Method | Use Case |
|--------|----------|
| **Email + Password** | Web dashboard login |
| **JWT Access Token** | API authentication (short-lived, 15 min) |
| **JWT Refresh Token** | Token renewal (long-lived, 7 days) |
| **API Key + Secret** | Third-party integrations (no expiry, revocable) |
| **OAuth 2.0** | Future: SSO integration |

## 7. Invoice Structure (ETA Format)

### 7.1 Document Header

```json
{
  "issuer": {
    "type": "B",
    "id": "123456789",
    "name": "Company Name",
    "address": {
      "branchID": "0",
      "country": "EG",
      "governate": "Cairo",
      "regionCity": "Nasr City",
      "street": "Main Street",
      "buildingNumber": "10"
    }
  },
  "receiver": {
    "type": "B",
    "id": "987654321",
    "name": "Customer Name",
    "address": {
      "country": "EG",
      "governate": "Giza",
      "regionCity": "6th October",
      "street": "Industrial Zone",
      "buildingNumber": "5"
    }
  },
  "documentType": "I",
  "documentTypeVersion": "1.0",
  "dateTimeIssued": "2024-01-15T10:30:00Z",
  "taxpayerActivityCode": "4620",
  "internalID": "INV-2024-0001"
}
```

### 7.2 Invoice Line Structure

```json
{
  "description": "Product Description",
  "itemType": "GPC",
  "itemCode": "10001234",
  "unitType": "EA",
  "quantity": 10,
  "unitValue": {
    "currencySold": "EGP",
    "amountEGP": 100.00
  },
  "salesTotal": 1000.00,
  "total": 1140.00,
  "valueDifference": 0,
  "totalTaxableFees": 0,
  "netTotal": 1000.00,
  "itemsDiscount": 0,
  "discount": {
    "rate": 0,
    "amount": 0
  },
  "taxableItems": [
    {
      "taxType": "T1",
      "amount": 140.00,
      "subType": "V001",
      "rate": 14
    }
  ]
}
```

## 8. Non-Functional Requirements

### 8.1 Performance

- API response time: < 200ms (p95) for CRUD operations
- ETA submission processing: < 5 seconds per document
- Concurrent users: Support 1,000+ simultaneous users
- Database queries: Optimized with proper indexing

### 8.2 Security

- All data encrypted at rest (AES-256) and in transit (TLS 1.3)
- Password hashing with bcrypt (cost factor 12)
- Rate limiting: 100 requests/minute per API key
- CORS configuration per tenant
- SQL injection prevention via Prisma parameterized queries
- XSS prevention via input sanitization
- CSRF protection for web sessions
- Audit logging for all sensitive operations

### 8.3 Reliability

- 99.9% uptime SLA
- Automatic retry for failed ETA submissions (exponential backoff)
- Database backups: Daily automated backups with 30-day retention
- Health check endpoints for monitoring

### 8.4 Scalability

- Horizontal scaling via Docker containers
- Stateless API design (JWT-based auth)
- Redis for distributed caching and session management
- BullMQ for distributed job processing
- Database connection pooling via PgBouncer

### 8.5 Compliance

- GDPR-ready data handling
- Egyptian data residency requirements
- Complete audit trail for all document operations
- Data retention policies per Egyptian tax law (5 years minimum)
