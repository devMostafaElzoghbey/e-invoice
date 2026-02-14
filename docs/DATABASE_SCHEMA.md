# 🗄️ Database Schema

## 1. Entity Relationship Diagram

```mermaid
erDiagram
    tenants ||--o{ users : has
    tenants ||--o{ companies : has
    tenants ||--o{ customers : has
    tenants ||--o{ invoices : has
    tenants ||--o{ api_keys : has
    tenants ||--o{ audit_logs : has

    users ||--o{ invoices : creates
    users ||--o{ audit_logs : performs

    companies ||--o{ invoices : issues
    companies ||--o{ customers : manages

    customers ||--o{ invoices : receives

    invoices ||--o{ invoice_lines : contains
    invoices ||--o{ eta_submissions : submitted_via
    invoices ||--o{ audit_logs : tracked_in

    invoice_lines ||--o{ invoice_taxes : has

    tenants {
        uuid id PK
        string name
        string slug UK
        string plan
        jsonb settings
        enum status
        timestamp trial_ends_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    users {
        uuid id PK
        uuid tenant_id FK
        string email UK
        string password_hash
        string first_name
        string last_name
        enum role
        boolean is_active
        timestamp last_login_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    companies {
        uuid id PK
        uuid tenant_id FK
        string name
        string tax_registration_number UK
        string activity_code
        string branch_id
        jsonb address
        string phone
        string email
        jsonb eta_credentials
        enum environment
        boolean is_default
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    customers {
        uuid id PK
        uuid tenant_id FK
        uuid company_id FK
        string name
        string tax_registration_number
        string national_id
        enum customer_type
        jsonb address
        string phone
        string email
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    invoices {
        uuid id PK
        uuid tenant_id FK
        uuid company_id FK
        uuid customer_id FK
        uuid created_by FK
        string internal_id UK
        enum document_type
        string document_type_version
        enum status
        string currency
        decimal total_sales
        decimal total_discount
        decimal net_amount
        decimal total_tax
        decimal total_amount
        decimal extra_discount
        jsonb extra_data
        timestamp issued_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    invoice_lines {
        uuid id PK
        uuid invoice_id FK
        integer line_number
        string description
        string item_type
        string item_code
        string unit_type
        decimal quantity
        decimal unit_value
        string currency_sold
        decimal amount_egp
        decimal sales_total
        decimal discount_rate
        decimal discount_amount
        decimal net_total
        decimal items_discount
        decimal total_taxable_fees
        decimal value_difference
        decimal total
        timestamp created_at
    }

    invoice_taxes {
        uuid id PK
        uuid invoice_line_id FK
        string tax_type
        string sub_type
        decimal rate
        decimal amount
        timestamp created_at
    }

    eta_submissions {
        uuid id PK
        uuid invoice_id FK
        uuid tenant_id FK
        string submission_uuid
        string document_uuid
        string long_id
        string hash_key
        enum status
        jsonb request_payload
        jsonb response_payload
        jsonb errors
        integer attempt_number
        timestamp submitted_at
        timestamp status_checked_at
        timestamp created_at
        timestamp updated_at
    }

    audit_logs {
        uuid id PK
        uuid tenant_id FK
        uuid user_id FK
        string entity_type
        uuid entity_id
        enum action
        jsonb old_values
        jsonb new_values
        string ip_address
        string user_agent
        timestamp created_at
    }

    api_keys {
        uuid id PK
        uuid tenant_id FK
        string name
        string key_prefix
        string key_hash UK
        jsonb permissions
        boolean is_active
        timestamp last_used_at
        timestamp expires_at
        timestamp created_at
        timestamp updated_at
    }
```

## 2. Table Definitions

### 2.1 `tenants`

The root entity for multi-tenant isolation. Every data record belongs to a tenant.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `UUID` | PK, DEFAULT gen_random_uuid() | Unique tenant identifier |
| `name` | `VARCHAR(255)` | NOT NULL | Organization name |
| `slug` | `VARCHAR(100)` | UNIQUE, NOT NULL | URL-safe identifier |
| `plan` | `VARCHAR(50)` | NOT NULL, DEFAULT 'free' | Subscription plan: free, starter, professional, enterprise |
| `settings` | `JSONB` | DEFAULT '{}' | Tenant-specific configuration |
| `status` | `ENUM` | NOT NULL, DEFAULT 'active' | active, suspended, cancelled |
| `max_users` | `INTEGER` | NOT NULL, DEFAULT 3 | Maximum allowed users |
| `max_invoices_per_month` | `INTEGER` | NOT NULL, DEFAULT 50 | Monthly invoice limit |
| `trial_ends_at` | `TIMESTAMPTZ` | NULL | Trial period expiration |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Record creation time |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Last update time |
| `deleted_at` | `TIMESTAMPTZ` | NULL | Soft delete timestamp |

**Indexes:**
- `idx_tenants_slug` — UNIQUE on `slug`
- `idx_tenants_status` — on `status`

---

### 2.2 `users`

System users with tenant-scoped access.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `UUID` | PK | Unique user identifier |
| `tenant_id` | `UUID` | FK → tenants.id, NOT NULL | Owning tenant |
| `email` | `VARCHAR(255)` | NOT NULL | User email (unique per tenant) |
| `password_hash` | `VARCHAR(255)` | NOT NULL | bcrypt hashed password |
| `first_name` | `VARCHAR(100)` | NOT NULL | First name |
| `last_name` | `VARCHAR(100)` | NOT NULL | Last name |
| `role` | `ENUM` | NOT NULL | super_admin, tenant_admin, accountant, viewer |
| `is_active` | `BOOLEAN` | NOT NULL, DEFAULT true | Account active status |
| `last_login_at` | `TIMESTAMPTZ` | NULL | Last successful login |
| `refresh_token_hash` | `VARCHAR(255)` | NULL | Hashed refresh token |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Record creation time |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Last update time |
| `deleted_at` | `TIMESTAMPTZ` | NULL | Soft delete timestamp |

**Indexes:**
- `idx_users_tenant_email` — UNIQUE on `(tenant_id, email)` WHERE `deleted_at IS NULL`
- `idx_users_tenant_id` — on `tenant_id`
- `idx_users_role` — on `role`

---

### 2.3 `companies`

Issuer companies (branches) registered with ETA.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `UUID` | PK | Unique company identifier |
| `tenant_id` | `UUID` | FK → tenants.id, NOT NULL | Owning tenant |
| `name` | `VARCHAR(255)` | NOT NULL | Company legal name |
| `tax_registration_number` | `VARCHAR(20)` | NOT NULL | ETA tax registration number |
| `activity_code` | `VARCHAR(10)` | NOT NULL | ETA activity code |
| `branch_id` | `VARCHAR(10)` | NOT NULL, DEFAULT '0' | Branch identifier |
| `address` | `JSONB` | NOT NULL | Structured address per ETA format |
| `phone` | `VARCHAR(20)` | NULL | Contact phone |
| `email` | `VARCHAR(255)` | NULL | Contact email |
| `eta_client_id` | `VARCHAR(255)` | NULL | ETA OAuth client ID |
| `eta_client_secret` | `TEXT` | NULL | ETA OAuth client secret (encrypted) |
| `eta_environment` | `ENUM` | NOT NULL, DEFAULT 'preproduction' | preproduction, production |
| `is_default` | `BOOLEAN` | NOT NULL, DEFAULT false | Default company for tenant |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Record creation time |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Last update time |
| `deleted_at` | `TIMESTAMPTZ` | NULL | Soft delete timestamp |

**Indexes:**
- `idx_companies_tenant_trn` — UNIQUE on `(tenant_id, tax_registration_number, branch_id)` WHERE `deleted_at IS NULL`
- `idx_companies_tenant_id` — on `tenant_id`

---

### 2.4 `customers`

Invoice receivers (buyers).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `UUID` | PK | Unique customer identifier |
| `tenant_id` | `UUID` | FK → tenants.id, NOT NULL | Owning tenant |
| `company_id` | `UUID` | FK → companies.id, NOT NULL | Associated company |
| `name` | `VARCHAR(255)` | NOT NULL | Customer name |
| `tax_registration_number` | `VARCHAR(20)` | NULL | Tax reg number (B2B) |
| `national_id` | `VARCHAR(14)` | NULL | National ID (B2C) |
| `customer_type` | `ENUM` | NOT NULL | B (business), P (person), F (foreigner) |
| `address` | `JSONB` | NOT NULL | Structured address |
| `phone` | `VARCHAR(20)` | NULL | Contact phone |
| `email` | `VARCHAR(255)` | NULL | Contact email |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Record creation time |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Last update time |
| `deleted_at` | `TIMESTAMPTZ` | NULL | Soft delete timestamp |

**Indexes:**
- `idx_customers_tenant_company` — on `(tenant_id, company_id)`
- `idx_customers_trn` — on `tax_registration_number` WHERE `tax_registration_number IS NOT NULL`

---

### 2.5 `invoices`

Core invoice documents.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `UUID` | PK | Unique invoice identifier |
| `tenant_id` | `UUID` | FK → tenants.id, NOT NULL | Owning tenant |
| `company_id` | `UUID` | FK → companies.id, NOT NULL | Issuing company |
| `customer_id` | `UUID` | FK → customers.id, NOT NULL | Receiving customer |
| `created_by` | `UUID` | FK → users.id, NOT NULL | Creating user |
| `internal_id` | `VARCHAR(50)` | NOT NULL | Sequential internal reference |
| `document_type` | `ENUM` | NOT NULL | I (invoice), C (credit), D (debit) |
| `document_type_version` | `VARCHAR(10)` | NOT NULL, DEFAULT '1.0' | ETA document version |
| `status` | `ENUM` | NOT NULL, DEFAULT 'draft' | draft, validated, signed, submitted, valid, invalid, cancelled, deleted |
| `currency` | `VARCHAR(3)` | NOT NULL, DEFAULT 'EGP' | ISO 4217 currency code |
| `total_sales` | `DECIMAL(18,5)` | NOT NULL, DEFAULT 0 | Sum of line sales totals |
| `total_discount` | `DECIMAL(18,5)` | NOT NULL, DEFAULT 0 | Sum of all discounts |
| `net_amount` | `DECIMAL(18,5)` | NOT NULL, DEFAULT 0 | Total sales minus discounts |
| `total_tax` | `DECIMAL(18,5)` | NOT NULL, DEFAULT 0 | Sum of all taxes |
| `total_amount` | `DECIMAL(18,5)` | NOT NULL, DEFAULT 0 | Final amount (net + tax) |
| `extra_discount` | `DECIMAL(18,5)` | NOT NULL, DEFAULT 0 | Document-level discount |
| `taxpayer_activity_code` | `VARCHAR(10)` | NOT NULL | Activity code for this invoice |
| `purchase_order_reference` | `VARCHAR(100)` | NULL | PO reference |
| `purchase_order_description` | `TEXT` | NULL | PO description |
| `references` | `JSONB` | DEFAULT '[]' | Related document references |
| `issued_at` | `TIMESTAMPTZ` | NOT NULL | Invoice issue date/time |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Record creation time |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Last update time |
| `deleted_at` | `TIMESTAMPTZ` | NULL | Soft delete timestamp |

**Indexes:**
- `idx_invoices_tenant_internal` — UNIQUE on `(tenant_id, company_id, internal_id)` WHERE `deleted_at IS NULL`
- `idx_invoices_tenant_status` — on `(tenant_id, status)`
- `idx_invoices_tenant_company` — on `(tenant_id, company_id)`
- `idx_invoices_tenant_customer` — on `(tenant_id, customer_id)`
- `idx_invoices_issued_at` — on `issued_at`
- `idx_invoices_created_by` — on `created_by`

---

### 2.6 `invoice_lines`

Individual line items within an invoice.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `UUID` | PK | Unique line identifier |
| `invoice_id` | `UUID` | FK → invoices.id, NOT NULL | Parent invoice |
| `line_number` | `INTEGER` | NOT NULL | Sequential line number |
| `description` | `TEXT` | NOT NULL | Item description |
| `item_type` | `VARCHAR(10)` | NOT NULL, DEFAULT 'GPC' | GPC or EGS |
| `item_code` | `VARCHAR(50)` | NOT NULL | GPC/EGS item code |
| `unit_type` | `VARCHAR(10)` | NOT NULL | UN/CEFACT unit code (EA, KG, etc.) |
| `quantity` | `DECIMAL(18,5)` | NOT NULL | Item quantity |
| `unit_value` | `DECIMAL(18,5)` | NOT NULL | Price per unit |
| `currency_sold` | `VARCHAR(3)` | NOT NULL, DEFAULT 'EGP' | Currency of sale |
| `amount_egp` | `DECIMAL(18,5)` | NOT NULL | Amount in EGP |
| `currency_exchange_rate` | `DECIMAL(18,5)` | NULL | Exchange rate if foreign currency |
| `sales_total` | `DECIMAL(18,5)` | NOT NULL | quantity * unit_value |
| `discount_rate` | `DECIMAL(5,2)` | NOT NULL, DEFAULT 0 | Discount percentage |
| `discount_amount` | `DECIMAL(18,5)` | NOT NULL, DEFAULT 0 | Discount amount |
| `net_total` | `DECIMAL(18,5)` | NOT NULL | sales_total - discount_amount |
| `items_discount` | `DECIMAL(18,5)` | NOT NULL, DEFAULT 0 | Additional item discount |
| `total_taxable_fees` | `DECIMAL(18,5)` | NOT NULL, DEFAULT 0 | Total taxable fees |
| `value_difference` | `DECIMAL(18,5)` | NOT NULL, DEFAULT 0 | Value difference |
| `total` | `DECIMAL(18,5)` | NOT NULL | Line total including tax |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Record creation time |

**Indexes:**
- `idx_invoice_lines_invoice` — on `invoice_id`
- `idx_invoice_lines_item_code` — on `item_code`

---

### 2.7 `invoice_taxes`

Tax items applied to invoice lines.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `UUID` | PK | Unique tax identifier |
| `invoice_line_id` | `UUID` | FK → invoice_lines.id, NOT NULL | Parent line item |
| `tax_type` | `VARCHAR(5)` | NOT NULL | ETA tax type code (T1–T12) |
| `sub_type` | `VARCHAR(10)` | NOT NULL | ETA tax sub-type code |
| `rate` | `DECIMAL(5,2)` | NOT NULL | Tax rate percentage |
| `amount` | `DECIMAL(18,5)` | NOT NULL | Calculated tax amount |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Record creation time |

**Indexes:**
- `idx_invoice_taxes_line` — on `invoice_line_id`
- `idx_invoice_taxes_type` — on `(tax_type, sub_type)`

---

### 2.8 `eta_submissions`

Tracks all submission attempts to the ETA portal.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `UUID` | PK | Unique submission identifier |
| `invoice_id` | `UUID` | FK → invoices.id, NOT NULL | Related invoice |
| `tenant_id` | `UUID` | FK → tenants.id, NOT NULL | Owning tenant |
| `submission_uuid` | `VARCHAR(100)` | NULL | ETA submission UUID |
| `document_uuid` | `VARCHAR(100)` | NULL | ETA document UUID |
| `long_id` | `TEXT` | NULL | ETA long ID for public URL |
| `hash_key` | `TEXT` | NULL | Document hash key |
| `status` | `ENUM` | NOT NULL, DEFAULT 'pending' | pending, submitted, valid, invalid, rejected, cancelled |
| `request_payload` | `JSONB` | NULL | Full request sent to ETA |
| `response_payload` | `JSONB` | NULL | Full response from ETA |
| `errors` | `JSONB` | NULL | Validation/submission errors |
| `attempt_number` | `INTEGER` | NOT NULL, DEFAULT 1 | Retry attempt number |
| `submitted_at` | `TIMESTAMPTZ` | NULL | When submitted to ETA |
| `status_checked_at` | `TIMESTAMPTZ` | NULL | Last status check time |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Record creation time |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Last update time |

**Indexes:**
- `idx_eta_submissions_invoice` — on `invoice_id`
- `idx_eta_submissions_tenant` — on `tenant_id`
- `idx_eta_submissions_uuid` — on `submission_uuid` WHERE `submission_uuid IS NOT NULL`
- `idx_eta_submissions_status` — on `status`

---

### 2.9 `audit_logs`

Immutable audit trail for all significant operations.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `UUID` | PK | Unique log identifier |
| `tenant_id` | `UUID` | FK → tenants.id, NOT NULL | Owning tenant |
| `user_id` | `UUID` | FK → users.id, NULL | Acting user (null for system) |
| `entity_type` | `VARCHAR(50)` | NOT NULL | Entity type (invoice, company, etc.) |
| `entity_id` | `UUID` | NOT NULL | Entity identifier |
| `action` | `ENUM` | NOT NULL | create, update, delete, submit, cancel, login, logout |
| `old_values` | `JSONB` | NULL | Previous state |
| `new_values` | `JSONB` | NULL | New state |
| `ip_address` | `INET` | NULL | Client IP address |
| `user_agent` | `TEXT` | NULL | Client user agent |
| `metadata` | `JSONB` | DEFAULT '{}' | Additional context |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Event timestamp |

**Indexes:**
- `idx_audit_logs_tenant` — on `tenant_id`
- `idx_audit_logs_entity` — on `(entity_type, entity_id)`
- `idx_audit_logs_user` — on `user_id`
- `idx_audit_logs_created` — on `created_at`
- `idx_audit_logs_action` — on `action`

> **Note:** Audit logs are append-only. No UPDATE or DELETE operations are permitted on this table.

---

### 2.10 `api_keys`

API keys for programmatic access.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `UUID` | PK | Unique key identifier |
| `tenant_id` | `UUID` | FK → tenants.id, NOT NULL | Owning tenant |
| `name` | `VARCHAR(100)` | NOT NULL | Human-readable key name |
| `key_prefix` | `VARCHAR(10)` | NOT NULL | First 8 chars for identification |
| `key_hash` | `VARCHAR(255)` | UNIQUE, NOT NULL | SHA-256 hash of the full key |
| `permissions` | `JSONB` | NOT NULL, DEFAULT '[]' | Allowed permissions |
| `is_active` | `BOOLEAN` | NOT NULL, DEFAULT true | Key active status |
| `last_used_at` | `TIMESTAMPTZ` | NULL | Last usage timestamp |
| `expires_at` | `TIMESTAMPTZ` | NULL | Expiration date (null = no expiry) |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Record creation time |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT NOW() | Last update time |

**Indexes:**
- `idx_api_keys_hash` — UNIQUE on `key_hash`
- `idx_api_keys_tenant` — on `tenant_id`
- `idx_api_keys_prefix` — on `key_prefix`

## 3. Enumerations

### 3.1 Prisma Enum Definitions

```prisma
enum TenantStatus {
  ACTIVE
  SUSPENDED
  CANCELLED
}

enum UserRole {
  SUPER_ADMIN
  TENANT_ADMIN
  ACCOUNTANT
  VIEWER
}

enum DocumentType {
  I  // Invoice
  C  // Credit Note
  D  // Debit Note
}

enum InvoiceStatus {
  DRAFT
  VALIDATED
  SIGNED
  SUBMITTED
  VALID
  INVALID
  CANCELLED
  DELETED
}

enum CustomerType {
  B  // Business
  P  // Person
  F  // Foreigner
}

enum ETAEnvironment {
  PREPRODUCTION
  PRODUCTION
}

enum ETASubmissionStatus {
  PENDING
  SUBMITTED
  VALID
  INVALID
  REJECTED
  CANCELLED
}

enum AuditAction {
  CREATE
  UPDATE
  DELETE
  SUBMIT
  CANCEL
  LOGIN
  LOGOUT
  API_KEY_CREATED
  API_KEY_REVOKED
}
```

## 4. Migration Strategy

### 4.1 Prisma Migrate Workflow

```bash
# Create a new migration
npx prisma migrate dev --name add_feature_x

# Apply migrations in production
npx prisma migrate deploy

# Reset database (development only)
npx prisma migrate reset
```

### 4.2 Seed Data

The seed script (`prisma/seed.ts`) creates:
- Default super admin user
- Sample tenant with demo data
- ETA tax type and sub-type reference data
- Activity code reference data
- Unit type reference data

## 5. Performance Considerations

### 5.1 Partitioning Strategy

For high-volume tenants, consider partitioning:
- `invoices` — by `tenant_id` (hash) or `issued_at` (range)
- `audit_logs` — by `created_at` (range, monthly)
- `eta_submissions` — by `created_at` (range)

### 5.2 Archival Policy

- Invoices older than 5 years: Archive to cold storage
- Audit logs older than 2 years: Archive to cold storage
- ETA submission payloads older than 1 year: Compress and archive
