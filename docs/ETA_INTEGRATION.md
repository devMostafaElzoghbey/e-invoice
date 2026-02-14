# 🏛️ ETA Integration Guide

## 1. Overview

This document details the integration with the Egypt Tax Authority (ETA) Electronic Invoicing System, covering authentication, document signing, submission, status tracking, and error handling.

## 2. ETA API Environments

| Environment | API Base URL | Identity Server |
|-------------|-------------|-----------------|
| **Pre-production** | `https://api.preprod.invoicing.eta.gov.eg` | `https://id.preprod.eta.gov.eg` |
| **Production** | `https://api.invoicing.eta.gov.eg` | `https://id.eta.gov.eg` |

## 3. Authentication Flow

### 3.1 OAuth 2.0 Client Credentials

ETA uses OAuth 2.0 client credentials grant for API authentication.

```mermaid
sequenceDiagram
    participant APP as E-Invoice System
    participant IDP as ETA Identity Server
    participant API as ETA API

    APP->>IDP: POST /connect/token
    Note right of APP: client_id, client_secret, grant_type=client_credentials, scope=InvoicingAPI
    IDP-->>APP: access_token + expires_in

    APP->>API: POST /api/v1/documentsubmissions
    Note right of APP: Authorization: Bearer access_token
    API-->>APP: Submission response
```

### 3.2 Token Request

```http
POST https://id.preprod.eta.gov.eg/connect/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id={ETA_CLIENT_ID}
&client_secret={ETA_CLIENT_SECRET}
&scope=InvoicingAPI
```

**Response:**
```json
{
  "access_token": "eyJhbG...",
  "expires_in": 3600,
  "token_type": "Bearer",
  "scope": "InvoicingAPI"
}
```

### 3.3 Token Caching Strategy

- Cache tokens in Redis with key: `eta:token:{companyId}`
- Set TTL to `expires_in - 300` (5 minutes before expiry)
- Implement token refresh on 401 responses
- Thread-safe token refresh using Redis locks

## 4. Digital Signing

### 4.1 Signing Requirements

ETA requires all documents to be digitally signed using an Egyptian Trust USB token (hardware security module). The signing process uses:

- **Algorithm**: ECDSA with SHA-256 (or RSA-PSS depending on token type)
- **Certificate**: X.509 certificate from Egypt Trust CA
- **Standard**: CAdES-BES (CMS Advanced Electronic Signatures)

### 4.2 Signing Flow

```mermaid
sequenceDiagram
    participant APP as E-Invoice System
    participant CANON as Canonicalization
    participant SIGN as Signing Service
    participant TOKEN as USB Token / HSM

    APP->>CANON: Serialize invoice to canonical string
    CANON-->>APP: Canonical string
    APP->>APP: Compute SHA-256 hash
    APP->>SIGN: Request signature
    SIGN->>TOKEN: Sign hash with private key
    TOKEN-->>SIGN: Digital signature
    SIGN-->>APP: Signed document with signature value
    APP->>APP: Attach signature to document
```

### 4.3 Canonicalization

The invoice must be serialized into a canonical string format before signing:

```typescript
function canonicalizeDocument(document: ETADocument): string {
  // 1. Serialize all fields in ETA-specified order
  // 2. Concatenate with double quotes around values
  // 3. Use specific format for numbers (5 decimal places)
  // 4. Handle nested objects recursively
  
  const parts: string[] = [];
  
  // Document header
  parts.push(`"issuer""`);
  parts.push(`"type""${document.issuer.type}"`);
  parts.push(`"id""${document.issuer.id}"`);
  parts.push(`"name""${document.issuer.name}"`);
  // ... address fields
  
  // Receiver
  parts.push(`"receiver""`);
  // ... receiver fields
  
  // Document details
  parts.push(`"documentType""${document.documentType}"`);
  parts.push(`"dateTimeIssued""${document.dateTimeIssued}"`);
  
  // Lines
  for (const line of document.invoiceLines) {
    // ... line fields with 5 decimal precision
  }
  
  return parts.join('');
}
```

### 4.4 Signing Service Architecture

For SaaS deployment, the signing service supports two modes:

**Mode 1: Server-Side Signing (HSM)**
- Hardware Security Module hosted in secure data center
- Certificates loaded into HSM
- Best for high-volume, automated signing
- Requires HSM infrastructure investment

**Mode 2: Client-Side Signing (USB Token)**
- Signing happens on the client machine via browser extension or desktop agent
- USB token remains with the taxpayer
- Document hash sent to client, signature returned
- More secure for individual businesses

### 4.5 Signing Service Interface

```typescript
interface SigningService {
  sign(documentHash: string, companyId: string): Promise<SignatureResult>;
  verify(document: string, signature: string): Promise<boolean>;
  getCertificateInfo(companyId: string): Promise<CertificateInfo>;
}

interface SignatureResult {
  signature: string;       // Base64-encoded signature
  signingTime: string;     // ISO 8601 timestamp
  certificateSerial: string;
  issuerName: string;
}
```

## 5. Document Submission

### 5.1 Submission Endpoint

```http
POST https://api.preprod.invoicing.eta.gov.eg/api/v1/documentsubmissions
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "documents": [
    {
      "issuer": { ... },
      "receiver": { ... },
      "documentType": "I",
      "documentTypeVersion": "1.0",
      "dateTimeIssued": "2024-01-15T10:30:00Z",
      "taxpayerActivityCode": "4620",
      "internalID": "INV-2024-0001",
      "invoiceLines": [ ... ],
      "totalSalesAmount": 10000.00,
      "totalDiscountAmount": 500.00,
      "netAmount": 9500.00,
      "taxTotals": [
        { "taxType": "T1", "amount": 1330.00 }
      ],
      "totalAmount": 10830.00,
      "extraDiscountAmount": 0,
      "totalItemsDiscountAmount": 0,
      "signatures": [
        {
          "signatureType": "I",
          "value": "BASE64_SIGNATURE_VALUE"
        }
      ]
    }
  ]
}
```

### 5.2 Submission Response

```json
{
  "submissionId": "SUBMISSION-UUID",
  "acceptedDocuments": [
    {
      "uuid": "DOCUMENT-UUID",
      "longId": "LONG-ID-FOR-PUBLIC-URL",
      "internalId": "INV-2024-0001",
      "hashKey": "HASH-KEY"
    }
  ],
  "rejectedDocuments": [
    {
      "internalId": "INV-2024-0002",
      "error": {
        "code": "ValidationError",
        "message": "Invalid tax registration number",
        "target": "issuer.id",
        "details": []
      }
    }
  ]
}
```

### 5.3 Batch Submission

ETA supports submitting up to **100 documents** per API call. The system batches documents for efficiency:

```mermaid
graph TD
    A[Invoice Queue] --> B{Batch Size >= 50 OR Timeout 30s?}
    B -->|Yes| C[Create Batch]
    B -->|No| A
    C --> D[Sign All Documents]
    D --> E[Submit Batch to ETA]
    E --> F{Response}
    F -->|Accepted| G[Update Status: SUBMITTED]
    F -->|Rejected| H[Log Errors + Notify]
    F -->|Partial| I[Process Each Document]
    G --> J[Schedule Status Check]
```

## 6. Status Tracking

### 6.1 Document Status Check

After submission, documents go through ETA validation. Poll for status:

```http
GET https://api.preprod.invoicing.eta.gov.eg/api/v1/documents/{documentUUID}/raw
Authorization: Bearer {access_token}
```

### 6.2 Status Values

| ETA Status | Internal Status | Description |
|------------|----------------|-------------|
| `Submitted` | `SUBMITTED` | Document received, pending validation |
| `Valid` | `VALID` | Document passed all validations |
| `Invalid` | `INVALID` | Document failed validation |
| `Rejected` | `REJECTED` | Document rejected by receiver |
| `Cancelled` | `CANCELLED` | Document cancelled by issuer |

### 6.3 Status Polling Strategy

```mermaid
graph TD
    A[Document Submitted] --> B[Wait 30 seconds]
    B --> C[Check Status via ETA API]
    C --> D{Status?}
    D -->|Submitted| E{Attempts < 20?}
    E -->|Yes| F[Exponential Backoff]
    F --> C
    E -->|No| G[Mark as Timeout + Alert]
    D -->|Valid| H[Update to VALID + Notify]
    D -->|Invalid| I[Update to INVALID + Log Errors]
    D -->|Rejected| J[Update to REJECTED + Notify]
```

**Polling Schedule:**
- First check: 30 seconds after submission
- Subsequent checks: Exponential backoff (1min, 2min, 4min, 8min...)
- Maximum attempts: 20 (covers ~24 hours)
- After max attempts: Mark as timeout, alert admin

## 7. Document Cancellation

### 7.1 Cancel Request

```http
PUT https://api.preprod.invoicing.eta.gov.eg/api/v1/documents/state/{documentUUID}/state
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "status": "cancelled",
  "reason": "Duplicate invoice issued in error"
}
```

### 7.2 Cancellation Rules

- Only `Valid` documents can be cancelled
- Cancellation must include a reason
- Cancellation is subject to ETA approval
- Time limit: Within the same tax period (typically same month)

## 8. Error Handling & Retry

### 8.1 ETA Error Codes

| Error Code | Description | Action |
|------------|-------------|--------|
| `ValidationError` | Document validation failed | Fix data, resubmit |
| `DuplicateInternalId` | Internal ID already exists | Generate new internal ID |
| `InvalidTaxpayerId` | Tax registration number invalid | Verify company TRN |
| `InvalidReceiverTaxId` | Receiver tax ID invalid | Verify customer TRN |
| `InvalidItemCode` | GPC/EGS code not found | Update item code |
| `Unauthorized` | Token expired or invalid | Refresh token, retry |
| `ServiceUnavailable` | ETA API temporarily down | Retry with backoff |
| `RateLimited` | Too many requests | Respect Retry-After header |

### 8.2 Retry Strategy

```typescript
const retryConfig = {
  // Network/transient errors: aggressive retry
  transient: {
    maxAttempts: 5,
    backoff: 'exponential',
    initialDelay: 5000,    // 5 seconds
    maxDelay: 300000,      // 5 minutes
    retryOn: [408, 429, 500, 502, 503, 504],
  },
  
  // Auth errors: single retry after token refresh
  auth: {
    maxAttempts: 2,
    backoff: 'fixed',
    initialDelay: 1000,
    retryOn: [401],
  },
  
  // Validation errors: no retry (requires manual fix)
  validation: {
    maxAttempts: 1,
    retryOn: [],
  },
};
```

### 8.3 Dead Letter Queue

Failed submissions that exhaust all retries are moved to a dead letter queue:

1. Job moved to `eta-submission-dlq` queue
2. Admin notification sent (email + in-app)
3. Manual review and resubmission available via admin panel
4. DLQ items retained for 30 days

## 9. Webhook Notifications

The system sends webhook notifications for ETA status changes:

```json
{
  "event": "invoice.eta_status_changed",
  "timestamp": "2024-01-15T10:36:00Z",
  "data": {
    "invoiceId": "inv_abc123",
    "internalId": "INV-2024-0001",
    "previousStatus": "SUBMITTED",
    "newStatus": "VALID",
    "etaDocumentUuid": "DOC-UUID-456",
    "etaLongId": "LONG-ID-789"
  }
}
```

## 10. ETA Code Tables

### 10.1 Unit Types (UN/CEFACT)

| Code | Description |
|------|-------------|
| `EA` | Each / Unit |
| `KG` | Kilogram |
| `M` | Meter |
| `LTR` | Liter |
| `HR` | Hour |
| `DAY` | Day |
| `MON` | Month |
| `CS` | Case |
| `BOX` | Box |
| `SET` | Set |

### 10.2 Country Codes (ISO 3166-1 alpha-2)

Standard ISO country codes. Egypt = `EG`.

### 10.3 Currency Codes (ISO 4217)

| Code | Currency |
|------|----------|
| `EGP` | Egyptian Pound |
| `USD` | US Dollar |
| `EUR` | Euro |
| `GBP` | British Pound |
| `SAR` | Saudi Riyal |
| `AED` | UAE Dirham |

## 11. Security Considerations

### 11.1 Credential Storage

- ETA client secrets are encrypted at rest using AES-256-GCM
- Encryption key stored in environment variable, not in database
- Key rotation supported without downtime

### 11.2 Request Logging

- All ETA API requests and responses are logged (with sensitive data redacted)
- Request payloads stored in `eta_submissions` table for audit
- Logs retained per Egyptian tax law requirements (5 years)

### 11.3 Network Security

- All ETA API calls use TLS 1.2+
- Certificate pinning for ETA endpoints (optional, configurable)
- Outbound firewall rules to restrict to ETA IP ranges
