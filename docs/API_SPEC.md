# 🔌 API Specification

## 1. Overview

The Egypt E-Invoice API is a RESTful JSON API following OpenAPI 3.0 standards. All endpoints are versioned under `/api/v1`.

**Base URL:** `https://api.einvoice.example.com/api/v1`

### 1.1 Common Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | Yes | `Bearer <jwt_token>` or `ApiKey <key>` |
| `Content-Type` | Yes (POST/PUT) | `application/json` |
| `X-Tenant-ID` | Auto | Extracted from JWT; required for API key auth |
| `X-Request-ID` | No | Client-provided request correlation ID |

### 1.2 Response Format

All responses follow a consistent envelope:

```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "pageSize": 20,
    "total": 150,
    "totalPages": 8
  }
}
```

Error responses:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invoice validation failed",
    "details": [
      { "field": "lines[0].quantity", "message": "Must be greater than 0" }
    ]
  },
  "requestId": "req_abc123"
}
```

### 1.3 Pagination

All list endpoints support cursor-based and offset pagination:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number |
| `pageSize` | integer | 20 | Items per page (max 100) |
| `sortBy` | string | `createdAt` | Sort field |
| `sortOrder` | string | `desc` | `asc` or `desc` |

---

## 2. Authentication Endpoints

### `POST /api/v1/auth/register`

Register a new tenant and admin user.

**Request Body:**
```json
{
  "tenantName": "Acme Corporation",
  "email": "admin@acme.com",
  "password": "SecureP@ss123",
  "firstName": "Ahmed",
  "lastName": "Hassan"
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "tenant": { "id": "t_abc123", "name": "Acme Corporation", "slug": "acme-corporation" },
    "user": { "id": "u_xyz789", "email": "admin@acme.com", "role": "TENANT_ADMIN" },
    "accessToken": "eyJhbG...",
    "refreshToken": "eyJhbG..."
  }
}
```

---

### `POST /api/v1/auth/login`

Authenticate and receive tokens.

**Request Body:**
```json
{
  "email": "admin@acme.com",
  "password": "SecureP@ss123"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbG...",
    "refreshToken": "eyJhbG...",
    "expiresIn": 900,
    "user": {
      "id": "u_xyz789",
      "email": "admin@acme.com",
      "firstName": "Ahmed",
      "lastName": "Hassan",
      "role": "TENANT_ADMIN"
    }
  }
}
```

---

### `POST /api/v1/auth/refresh`

Refresh an expired access token.

**Request Body:**
```json
{
  "refreshToken": "eyJhbG..."
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbG...",
    "expiresIn": 900
  }
}
```

---

### `POST /api/v1/auth/logout`

Invalidate the current session.

**Response:** `200 OK`

---

### `POST /api/v1/auth/forgot-password`

Request a password reset email.

**Request Body:**
```json
{
  "email": "admin@acme.com"
}
```

**Response:** `200 OK`

---

### `POST /api/v1/auth/reset-password`

Reset password with token.

**Request Body:**
```json
{
  "token": "reset_token_here",
  "newPassword": "NewSecureP@ss456"
}
```

**Response:** `200 OK`

---

## 3. Company Endpoints

### `GET /api/v1/companies`

List all companies for the current tenant.

**Query Parameters:** Standard pagination + `search` (name/TRN filter)

**Response:** `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": "c_abc123",
      "name": "Acme Egypt LLC",
      "taxRegistrationNumber": "123456789",
      "activityCode": "4620",
      "branchId": "0",
      "address": {
        "country": "EG",
        "governate": "Cairo",
        "regionCity": "Nasr City",
        "street": "Main Street",
        "buildingNumber": "10"
      },
      "etaEnvironment": "PREPRODUCTION",
      "isDefault": true,
      "createdAt": "2024-01-15T10:30:00Z"
    }
  ],
  "meta": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

---

### `POST /api/v1/companies`

Create a new company. **Roles:** `TENANT_ADMIN`

**Request Body:**
```json
{
  "name": "Acme Egypt LLC",
  "taxRegistrationNumber": "123456789",
  "activityCode": "4620",
  "branchId": "0",
  "address": {
    "country": "EG",
    "governate": "Cairo",
    "regionCity": "Nasr City",
    "street": "Main Street",
    "buildingNumber": "10"
  },
  "phone": "+201234567890",
  "email": "info@acme-egypt.com",
  "etaClientId": "eta_client_id",
  "etaClientSecret": "eta_client_secret",
  "etaEnvironment": "PREPRODUCTION",
  "isDefault": true
}
```

**Response:** `201 Created`

---

### `GET /api/v1/companies/:id`

Get company details.

---

### `PUT /api/v1/companies/:id`

Update company details. **Roles:** `TENANT_ADMIN`

---

### `DELETE /api/v1/companies/:id`

Soft-delete a company. **Roles:** `TENANT_ADMIN`

---

### `POST /api/v1/companies/:id/validate-eta`

Validate ETA credentials by attempting authentication. **Roles:** `TENANT_ADMIN`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "valid": true,
    "environment": "PREPRODUCTION",
    "message": "ETA credentials validated successfully"
  }
}
```

---

## 4. Customer Endpoints

### `GET /api/v1/customers`

List customers. Supports filtering by `companyId`, `customerType`, `search`.

---

### `POST /api/v1/customers`

Create a new customer. **Roles:** `TENANT_ADMIN`, `ACCOUNTANT`

**Request Body:**
```json
{
  "companyId": "c_abc123",
  "name": "Customer Corp",
  "taxRegistrationNumber": "987654321",
  "customerType": "B",
  "address": {
    "country": "EG",
    "governate": "Giza",
    "regionCity": "6th October",
    "street": "Industrial Zone",
    "buildingNumber": "5"
  },
  "phone": "+201098765432",
  "email": "billing@customer-corp.com"
}
```

**Response:** `201 Created`

---

### `GET /api/v1/customers/:id`

Get customer details.

---

### `PUT /api/v1/customers/:id`

Update customer. **Roles:** `TENANT_ADMIN`, `ACCOUNTANT`

---

### `DELETE /api/v1/customers/:id`

Soft-delete customer. **Roles:** `TENANT_ADMIN`

---

## 5. Invoice Endpoints

### `GET /api/v1/invoices`

List invoices with filtering and pagination.

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `companyId` | UUID | Filter by issuing company |
| `customerId` | UUID | Filter by customer |
| `status` | string | Filter by status |
| `documentType` | string | I, C, or D |
| `dateFrom` | ISO date | Issue date from |
| `dateTo` | ISO date | Issue date to |
| `search` | string | Search internal ID |
| `page` | integer | Page number |
| `pageSize` | integer | Items per page |

---

### `POST /api/v1/invoices`

Create a new invoice. **Roles:** `TENANT_ADMIN`, `ACCOUNTANT`, `API_USER`

**Request Body:**
```json
{
  "companyId": "c_abc123",
  "customerId": "cust_xyz789",
  "documentType": "I",
  "taxpayerActivityCode": "4620",
  "issuedAt": "2024-01-15T10:30:00Z",
  "currency": "EGP",
  "extraDiscount": 0,
  "purchaseOrderReference": "PO-2024-001",
  "lines": [
    {
      "description": "Software License - Annual",
      "itemType": "GPC",
      "itemCode": "10001234",
      "unitType": "EA",
      "quantity": 1,
      "unitValue": 10000.00,
      "currencySold": "EGP",
      "amountEGP": 10000.00,
      "discountRate": 5,
      "discountAmount": 500.00,
      "taxes": [
        {
          "taxType": "T1",
          "subType": "V001",
          "rate": 14
        }
      ]
    }
  ]
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "inv_abc123",
    "internalId": "INV-2024-0001",
    "documentType": "I",
    "status": "DRAFT",
    "totalSales": 10000.00,
    "totalDiscount": 500.00,
    "netAmount": 9500.00,
    "totalTax": 1330.00,
    "totalAmount": 10830.00,
    "lines": [ ... ],
    "createdAt": "2024-01-15T10:30:00Z"
  }
}
```

---

### `GET /api/v1/invoices/:id`

Get full invoice details including lines, taxes, and ETA submission history.

---

### `PUT /api/v1/invoices/:id`

Update a draft invoice. Only invoices in `DRAFT` status can be updated.

**Roles:** `TENANT_ADMIN`, `ACCOUNTANT`, `API_USER`

---

### `DELETE /api/v1/invoices/:id`

Soft-delete a draft invoice. Only `DRAFT` invoices can be deleted.

**Roles:** `TENANT_ADMIN`, `ACCOUNTANT`

---

### `POST /api/v1/invoices/:id/validate`

Validate an invoice against ETA rules without submitting.

**Roles:** `TENANT_ADMIN`, `ACCOUNTANT`, `API_USER`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "valid": true,
    "warnings": [],
    "errors": []
  }
}
```

---

### `POST /api/v1/invoices/:id/submit`

Submit an invoice to the Egypt Tax Authority.

**Roles:** `TENANT_ADMIN`, `ACCOUNTANT`, `API_USER`

**Response:** `202 Accepted`
```json
{
  "success": true,
  "data": {
    "invoiceId": "inv_abc123",
    "status": "SUBMITTED",
    "submissionId": "sub_def456",
    "message": "Invoice queued for ETA submission"
  }
}
```

---

### `POST /api/v1/invoices/:id/cancel`

Request cancellation of a submitted invoice.

**Roles:** `TENANT_ADMIN`

**Request Body:**
```json
{
  "reason": "Duplicate invoice issued in error"
}
```

**Response:** `200 OK`

---

### `GET /api/v1/invoices/:id/eta-status`

Get the latest ETA submission status for an invoice.

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "invoiceId": "inv_abc123",
    "etaStatus": "VALID",
    "submissionUuid": "ETA-UUID-123",
    "documentUuid": "DOC-UUID-456",
    "longId": "ETA-LONG-ID",
    "submittedAt": "2024-01-15T10:35:00Z",
    "lastCheckedAt": "2024-01-15T10:36:00Z"
  }
}
```

---

### `POST /api/v1/invoices/bulk-submit`

Submit multiple invoices to ETA in a single batch.

**Roles:** `TENANT_ADMIN`, `ACCOUNTANT`

**Request Body:**
```json
{
  "invoiceIds": ["inv_abc123", "inv_def456", "inv_ghi789"]
}
```

**Response:** `202 Accepted`
```json
{
  "success": true,
  "data": {
    "queued": 3,
    "results": [
      { "invoiceId": "inv_abc123", "status": "queued" },
      { "invoiceId": "inv_def456", "status": "queued" },
      { "invoiceId": "inv_ghi789", "status": "error", "message": "Invoice not in valid state" }
    ]
  }
}
```

---

### `GET /api/v1/invoices/:id/pdf`

Download invoice as PDF.

**Response:** `200 OK` with `Content-Type: application/pdf`

---

## 6. Report Endpoints

### `GET /api/v1/reports/summary`

Get invoice summary statistics.

**Query Parameters:** `companyId`, `dateFrom`, `dateTo`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "totalInvoices": 150,
    "totalAmount": 1500000.00,
    "totalTax": 210000.00,
    "byStatus": {
      "DRAFT": 10,
      "VALID": 120,
      "INVALID": 5,
      "CANCELLED": 15
    },
    "byDocumentType": {
      "I": 130,
      "C": 15,
      "D": 5
    }
  }
}
```

---

### `GET /api/v1/reports/tax-summary`

Get tax breakdown report.

**Query Parameters:** `companyId`, `dateFrom`, `dateTo`, `taxType`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "period": { "from": "2024-01-01", "to": "2024-01-31" },
    "taxes": [
      { "taxType": "T1", "subType": "V001", "totalAmount": 180000.00, "invoiceCount": 120 },
      { "taxType": "T1", "subType": "V002", "totalAmount": 0, "invoiceCount": 10 }
    ],
    "grandTotal": 180000.00
  }
}
```

---

### `GET /api/v1/reports/eta-submissions`

Get ETA submission status report.

**Query Parameters:** `companyId`, `dateFrom`, `dateTo`, `status`

---

### `POST /api/v1/reports/export`

Generate and download a report in Excel/CSV format.

**Request Body:**
```json
{
  "reportType": "invoices",
  "format": "xlsx",
  "filters": {
    "companyId": "c_abc123",
    "dateFrom": "2024-01-01",
    "dateTo": "2024-01-31"
  }
}
```

**Response:** `202 Accepted` — Report generation is queued; download URL provided via webhook/polling.

---

## 7. Admin Endpoints

### `GET /api/v1/admin/tenants`

List all tenants. **Roles:** `SUPER_ADMIN`

---

### `POST /api/v1/admin/tenants`

Create a new tenant. **Roles:** `SUPER_ADMIN`

---

### `PUT /api/v1/admin/tenants/:id`

Update tenant settings. **Roles:** `SUPER_ADMIN`

---

### `PUT /api/v1/admin/tenants/:id/suspend`

Suspend a tenant. **Roles:** `SUPER_ADMIN`

---

### `GET /api/v1/admin/stats`

Get platform-wide statistics. **Roles:** `SUPER_ADMIN`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "totalTenants": 250,
    "activeTenants": 230,
    "totalUsers": 1500,
    "totalInvoices": 50000,
    "invoicesToday": 350,
    "etaSubmissionsToday": 320,
    "etaSuccessRate": 98.5
  }
}
```

---

## 8. User Management Endpoints

### `GET /api/v1/users`

List users in current tenant. **Roles:** `TENANT_ADMIN`

---

### `POST /api/v1/users`

Invite a new user. **Roles:** `TENANT_ADMIN`

**Request Body:**
```json
{
  "email": "accountant@acme.com",
  "firstName": "Sara",
  "lastName": "Mohamed",
  "role": "ACCOUNTANT"
}
```

---

### `PUT /api/v1/users/:id`

Update user details/role. **Roles:** `TENANT_ADMIN`

---

### `DELETE /api/v1/users/:id`

Deactivate a user. **Roles:** `TENANT_ADMIN`

---

### `PUT /api/v1/users/me`

Update own profile (any authenticated user).

---

### `PUT /api/v1/users/me/password`

Change own password.

---

## 9. API Key Endpoints

### `GET /api/v1/api-keys`

List API keys for current tenant. **Roles:** `TENANT_ADMIN`

---

### `POST /api/v1/api-keys`

Generate a new API key. **Roles:** `TENANT_ADMIN`

**Request Body:**
```json
{
  "name": "ERP Integration",
  "permissions": ["invoices:create", "invoices:read", "invoices:submit"],
  "expiresAt": "2025-12-31T23:59:59Z"
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "ak_abc123",
    "name": "ERP Integration",
    "key": "einv_sk_a1b2c3d4e5f6...",
    "keyPrefix": "einv_sk_",
    "permissions": ["invoices:create", "invoices:read", "invoices:submit"],
    "expiresAt": "2025-12-31T23:59:59Z",
    "createdAt": "2024-01-15T10:30:00Z"
  }
}
```

> ⚠️ The full API key is only returned once at creation time.

---

### `DELETE /api/v1/api-keys/:id`

Revoke an API key. **Roles:** `TENANT_ADMIN`

---

## 10. Audit Log Endpoints

### `GET /api/v1/audit-logs`

Query audit logs. **Roles:** `TENANT_ADMIN`

**Query Parameters:** `entityType`, `entityId`, `action`, `userId`, `dateFrom`, `dateTo`

---

## 11. Health Check Endpoints

### `GET /api/v1/health`

Basic health check (public, no auth).

**Response:** `200 OK`
```json
{
  "status": "ok",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

---

### `GET /api/v1/health/detailed`

Detailed health check with dependency status. **Roles:** `SUPER_ADMIN`

**Response:** `200 OK`
```json
{
  "status": "ok",
  "uptime": 86400,
  "dependencies": {
    "database": { "status": "ok", "latency": 5 },
    "redis": { "status": "ok", "latency": 2 },
    "eta_api": { "status": "ok", "latency": 150 }
  }
}
```

---

## 12. Rate Limiting

| Endpoint Group | Limit | Window |
|---------------|-------|--------|
| Authentication | 10 requests | 1 minute |
| Invoice CRUD | 100 requests | 1 minute |
| ETA Submission | 30 requests | 1 minute |
| Reports | 20 requests | 1 minute |
| Admin | 50 requests | 1 minute |
| Health | Unlimited | — |

Rate limit headers are included in all responses:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1705312260
```

## 13. HTTP Status Codes

| Code | Usage |
|------|-------|
| `200` | Successful GET, PUT, DELETE |
| `201` | Successful POST (resource created) |
| `202` | Accepted (async processing) |
| `400` | Bad request / validation error |
| `401` | Unauthorized (missing/invalid token) |
| `403` | Forbidden (insufficient permissions) |
| `404` | Resource not found |
| `409` | Conflict (duplicate resource) |
| `422` | Unprocessable entity (business rule violation) |
| `429` | Too many requests (rate limited) |
| `500` | Internal server error |
