# API Design Principles

**Document Owner:** [Team Name]  
**Last Updated:** [Date]  
**Version:** 2.0

---

## Executive Summary

This document defines comprehensive API design principles covering three primary API styles: REST, GraphQL, and gRPC. It provides guidance on selecting the appropriate style for a given use case and establishes consistent design patterns across all API types.

**Key decisions:**
- **REST** is the default choice for public APIs, partner integrations, and general-purpose services.
- **GraphQL** is preferred for frontend-facing APIs (BFF pattern) where clients need flexible data retrieval.
- **gRPC** is the choice for high-performance internal service-to-service communication.

All APIs, regardless of style, must adhere to the cross-cutting principles of security, observability, and lifecycle management defined in Part 5.

---

## Table of Contents

### Part 1: Universal Principles
- [1. Introduction](#1-introduction)
- [2. Core Design Philosophy](#2-core-design-philosophy)
- [3. API Style Selection Guide](#3-api-style-selection-guide)

### Part 2: REST API Design
- [4. REST Fundamentals](#4-rest-fundamentals)
- [5. REST Resource Design](#5-rest-resource-design)
- [6. REST Operations and Methods](#6-rest-operations-and-methods)
- [7. REST Request and Response Standards](#7-rest-request-and-response-standards)
- [8. REST Error Handling](#8-rest-error-handling)
- [9. REST Versioning](#9-rest-versioning)

### Part 3: GraphQL API Design
- [10. GraphQL Fundamentals](#10-graphql-fundamentals)
- [11. GraphQL Schema Design](#11-graphql-schema-design)
- [12. GraphQL Operations](#12-graphql-operations)
- [13. GraphQL Error Handling](#13-graphql-error-handling)
- [14. GraphQL Performance and Security](#14-graphql-performance-and-security)
- [15. GraphQL Versioning and Evolution](#15-graphql-versioning-and-evolution)

### Part 4: gRPC API Design
- [16. gRPC Fundamentals](#16-grpc-fundamentals)
- [17. gRPC Service Design](#17-grpc-service-design)
- [18. gRPC Message Design](#18-grpc-message-design)
- [19. gRPC Error Handling](#19-grpc-error-handling)
- [20. gRPC Streaming Patterns](#20-grpc-streaming-patterns)
- [21. gRPC Versioning](#21-grpc-versioning)

### Part 5: Cross-Cutting Concerns
- [22. Security](#22-security)
- [23. Documentation](#23-documentation)
- [24. Observability and Operations](#24-observability-and-operations)
- [25. API Lifecycle and Ownership](#25-api-lifecycle-and-ownership)

### Appendices
- [Appendix A: REST Quick Reference](#appendix-a-rest-quick-reference)
- [Appendix B: GraphQL Quick Reference](#appendix-b-graphql-quick-reference)
- [Appendix C: gRPC Quick Reference](#appendix-c-grpc-quick-reference)
- [Appendix D: Protocol Comparison Matrix](#appendix-d-protocol-comparison-matrix)
- [References and Citations](#references-and-citations)

---

# Part 1: Universal Principles

---

## 1. Introduction

### 1.1 Purpose

This document defines design principles for APIs. It establishes a consistent approach to API design across REST, GraphQL and gRPC, prioritising consumer experience, maintainability and security.

### 1.2 Scope

These principles apply to:

- Internal APIs (service-to-service)
- Partner APIs (B2B integrations)
- Public APIs (external developer consumption)

Across all supported API styles:

- **REST** – Resource-oriented APIs over HTTP
- **GraphQL** – Query language for flexible data retrieval
- **gRPC** – High-performance RPC framework using Protocol Buffers

### 1.3 How to Use This Document

1. Start with **Part 1** to understand universal principles and select the appropriate API style.
2. Refer to the relevant **style-specific section** (Parts 2–4) for detailed design guidance.
3. Apply the **cross-cutting concerns** in Part 5 regardless of style choice.

For development practices and tooling standards, refer to the companion document: **API Development Practices and Tooling** [INT-6].

---

## 2. Core Design Philosophy

These principles apply regardless of the API style chosen.

### 2.1 API-First Thinking

APIs are products, not afterthoughts. Design the API contract before writing implementation code. The contract is the first deliverable and should be reviewed independently of the implementation.

| API Style | Contract Format |
|-----------|-----------------|
| REST | OpenAPI 3.x specification [REF-7] |
| GraphQL | Schema Definition Language (SDL) |
| gRPC | Protocol Buffer (.proto) files [REF-8] |

### 2.2 Consumer-Centric Design

Design APIs from the consumer's perspective, not the provider's data model. Ask: "What does the consumer need to achieve?" rather than "What data do we have?".

### 2.3 Consistency over Cleverness

Predictable, consistent APIs are more valuable than clever ones. A developer familiar with one of our APIs should feel immediately comfortable with any other API using the same style.

### 2.4 Evolvability

Design APIs to evolve without breaking existing consumers. Assume the first version will not be the last. Prefer non-breaking changes and additive evolution wherever possible [REF-1].

### 2.5 Secure and Compliant by Design

Security and compliance are first-class design concerns, not implementation details.

- Assume that an API may eventually be exposed beyond its original boundary.
- Design with least privilege and data minimisation in mind [INT-2].
- Consider regulatory and audit requirements when designing resources and operations [INT-4].

### 2.6 Observable by Default

APIs must be designed to be operable in production from day one.

- Every request should be traceable end-to-end via correlation or trace identifiers [INT-3].
- APIs should emit metrics and logs that allow teams to detect, diagnose and fix issues quickly.
- Observability concerns should be treated as part of the API's design, not as an afterthought.

---

## 3. API Style Selection Guide

### 3.1 Decision Framework

Selecting the right API style is a critical architectural decision. Use this framework:

```mermaid
flowchart TD
    Start([API Style Selection]) --> Q1{PUBLIC or<br/>PARTNER-FACING<br/>API?}

    Q1 -->|YES| REST1[REST<br/>unless specific GraphQL requirement]
    Q1 -->|NO| Q2{ULTRA-LOW LATENCY<br/>or STREAMING<br/>critical?}

    Q2 -->|YES| gRPC1[gRPC]
    Q2 -->|NO| Q3{Consumers need<br/>FLEXIBLE, CLIENT-DRIVEN<br/>queries?}

    Q3 -->|YES| GraphQL1[GraphQL]
    Q3 -->|NO| Q4{SERVICE-TO-SERVICE<br/>within controlled<br/>environment?}

    Q4 -->|YES| gRPC2[gRPC preferred<br/>or REST]
    Q4 -->|NO| REST2[REST]

    Default[When in doubt:<br/>Choose REST]

    style Start fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style REST1 fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
    style REST2 fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
    style gRPC1 fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style gRPC2 fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style GraphQL1 fill:#f8bbd0,stroke:#c2185b,stroke-width:3px
    style Default fill:#e0e0e0,stroke:#424242,stroke-width:2px
    style Q1 fill:#e1f5fe,stroke:#0277bd
    style Q2 fill:#e1f5fe,stroke:#0277bd
    style Q3 fill:#e1f5fe,stroke:#0277bd
    style Q4 fill:#e1f5fe,stroke:#0277bd
```

### 3.2 Comparison Overview

| Characteristic | REST | GraphQL | gRPC |
|----------------|------|---------|------|
| **Primary use case** | General-purpose web APIs | Flexible client queries | High-performance internal services |
| **Data format** | JSON | JSON | Protocol Buffers (binary) |
| **Transport** | HTTP/1.1 or HTTP/2 | HTTP/1.1 or HTTP/2 | HTTP/2 (required) |
| **Contract** | OpenAPI | SDL Schema | .proto files |
| **Browser support** | Native | Native | Requires grpc-web proxy |
| **Streaming** | Limited (SSE, WebSocket) | Subscriptions | Native bidirectional |
| **Caching** | HTTP caching (native) | Complex (query-dependent) | Application-level |
| **Learning curve** | Low | Medium | Medium-High |
| **Tooling maturity** | Excellent | Good | Good |

### 3.3 When to Use REST

REST is the **default choice** for most APIs.

**Choose REST when:**

- Building public or partner-facing APIs where broad accessibility matters.
- Consumers are web browsers or mobile apps with varying capabilities.
- HTTP caching would significantly benefit performance.
- The team or consumers are less familiar with GraphQL or gRPC.
- The API models well as resources with standard CRUD operations.
- Integration with existing infrastructure (API gateways, WAFs) is required.

**REST strengths:**
- Universal HTTP support across all platforms and languages.
- Mature tooling, documentation and developer familiarity.
- Native HTTP caching via `Cache-Control`, `ETag`, etc.
- Clear separation of concerns via HTTP methods and status codes.

**REST limitations:**
- Over-fetching (getting more data than needed) or under-fetching (multiple round trips).
- Fixed response structures may not suit all client needs.
- No native streaming support (requires SSE or WebSocket).

### 3.4 When to Use GraphQL

**Choose GraphQL when:**

- Consumers need to retrieve related data in a single request (avoiding multiple round trips).
- Different consumers need different views of the same data (mobile vs web vs internal).
- The API serves a frontend (BFF pattern) with rapidly evolving UI requirements.
- Over-fetching or under-fetching is a significant problem with REST endpoints.
- The domain is highly interconnected (graph-like relationships).

**GraphQL strengths:**
- Client-driven queries reduce over-fetching and under-fetching.
- Single endpoint simplifies client configuration.
- Strong typing via schema provides excellent developer experience.
- Introspection enables powerful tooling and documentation.

**GraphQL limitations:**
- More complex to secure (query complexity attacks, field-level authorisation).
- Caching is harder than REST (no native HTTP caching).
- N+1 query problems require careful resolver design (use DataLoader).
- Not ideal for simple CRUD, file uploads, or operations without return data.

### 3.5 When to Use gRPC

**Choose gRPC when:**

- Ultra-low latency and high throughput are critical requirements.
- Service-to-service communication in a controlled (internal) environment.
- Streaming data (real-time feeds, bidirectional communication) is required.
- Strong contract enforcement with code generation is desired.
- Polyglot environments where type-safe clients in multiple languages are needed.

**gRPC strengths:**
- Binary serialisation (Protocol Buffers) is faster and smaller than JSON.
- HTTP/2 provides multiplexing, header compression and bidirectional streaming.
- Strong typing and code generation reduce integration errors.
- Native support for all streaming patterns.

**gRPC limitations:**
- No native browser support (requires grpc-web proxy).
- Binary format is not human-readable (harder to debug without tooling).
- Less mature ecosystem for API gateways and observability.
- Not suitable for public APIs consumed by arbitrary clients.

### 3.6 Hybrid Approaches

It is common and acceptable to use multiple API styles within a system:

**Pattern 1: REST external, gRPC internal**

```mermaid
graph LR
    Client[Client] <-->|REST/JSON| Gateway[API Gateway]
    Gateway <-->|gRPC/Protobuf| Services[Services]

    style Client fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style Gateway fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style Services fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
```

**Pattern 2: GraphQL BFF with REST/gRPC backends**

```mermaid
graph LR
    WebApp[Web App] <-->|GraphQL| BFF[BFF Gateway]
    BFF <-->|REST/gRPC| APIs[Domain APIs]

    style WebApp fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style BFF fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style APIs fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
```

**Pattern 3: GraphQL Federation**

```mermaid
graph LR
    Client[Client] <-->|GraphQL| Gateway[Gateway]
    Gateway <-->|GraphQL| Subgraphs[Subgraphs]

    style Client fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style Gateway fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style Subgraphs fill:#fce4ec,stroke:#c2185b,stroke-width:2px
```

**When using hybrid approaches:**
- Maintain consistent domain terminology across styles.
- Ensure observability spans all styles (unified tracing).
- Document the style boundaries clearly.
- Consider transformation overhead at boundaries.

---

# Part 2: REST API Design

---

## 4. REST Fundamentals

### 4.1 Core Principles

REST (Representational State Transfer) is an architectural style based on:

- **Resources:** Everything is a resource identified by a URI.
- **Representations:** Resources are transferred as representations (typically JSON).
- **Statelessness:** Each request contains all information needed to process it.
- **Uniform interface:** Standard HTTP methods and status codes.

### 4.2 When REST Excels

- Public APIs with diverse consumer capabilities.
- CRUD operations on well-defined resources.
- Scenarios benefiting from HTTP caching.
- Teams requiring broad tooling support.

---

## 5. REST Resource Design

### 5.1 RESTful Resource Modelling

Model resources (nouns), not actions (verbs). Resources represent business entities or concepts [REF-1].

**Preferred:**
```http
GET /accounts/{accountId}/transactions
```

**Avoid:**
```http
GET /getTransactionsForAccount?accountId=123
```

### 5.2 URI Naming Conventions

- Use lowercase letters.
- Use hyphens (`-`) to separate words in path segments.
- Use plural nouns for collection resources.
- Use camelCase for query parameters.

```http
GET /payment-requests
GET /payment-requests/{paymentRequestId}
GET /accounts/{accountId}/direct-debits?pageSize=20
```

### 5.3 Resource Hierarchy

Limit nesting to two levels. Promote deeply nested resources to top level.

**Acceptable:**
```http
GET /customers/{customerId}/accounts
GET /accounts/{accountId}/transactions
```

**Avoid:**
```http
GET /customers/{customerId}/accounts/{accountId}/transactions/{transactionId}/disputes
```

**Promote instead:**
```http
GET /disputes/{disputeId}
GET /disputes?transactionId={transactionId}
```

---

## 6. REST Operations and Methods

### 6.1 HTTP Method Semantics

| Method | Purpose | Idempotent | Safe |
|--------|---------|------------|------|
| GET | Retrieve resource(s) | Yes | Yes |
| POST | Create resource or trigger action | No | No |
| PUT | Full replacement of resource | Yes | No |
| PATCH | Partial update of resource | No* | No |
| DELETE | Remove resource | Yes | No |

\* PATCH can be made idempotent with careful design.

### 6.2 Idempotency

For non-idempotent operations requiring idempotency (e.g., payment creation), support `Idempotency-Key` [INT-1]:

```http
POST /payments
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
Content-Type: application/json

{ "amount": "100.00", "currency": "AUD", "toAccount": "acc-789" }
```

### 6.3 Bulk Operations

Prefer batch endpoints for multiple resources:

```http
POST /accounts:batchGet
Content-Type: application/json

{ "ids": ["acc-123", "acc-456", "acc-789"] }
```

### 6.4 Complete HTTP Request/Response Examples

Understanding the semantic definition of HTTP methods is necessary, but seeing them in action through complete request and response examples is essential for practical implementation. The following examples demonstrate the full HTTP exchange for each method, including all relevant headers, status codes, and payloads.

#### GET: Retrieving a Resource

**Request:**
```http
GET /v1/accounts/acc-123 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Accept: application/json
```

**Response (Success):**
```http
HTTP/1.1 200 OK
Content-Type: application/json
ETag: "a1b2c3d4e5f6"
Cache-Control: private, max-age=300

{
  "id": "acc-123",
  "accountName": "Everyday Access",
  "balance": { "amount": "1250.00", "currency": "AUD" },
  "status": "active",
  "createdAt": "2025-01-15T10:30:00Z"
}
```

**Response (Not Found):**
```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "type": "https://api.example.com/problems/resource-not-found",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "Account acc-123 does not exist.",
  "traceId": "req_abc123"
}
```

#### POST: Creating a New Resource

**Request:**
```http
POST /v1/accounts HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000

{
  "accountName": "Savings Account",
  "accountType": "SAVINGS",
  "currency": "AUD"
}
```

**Response (Success):**
```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /v1/accounts/acc-456
ETag: "b2c3d4e5f6g7"

{
  "id": "acc-456",
  "accountName": "Savings Account",
  "accountType": "SAVINGS",
  "currency": "AUD",
  "balance": { "amount": "0.00", "currency": "AUD" },
  "status": "active",
  "createdAt": "2025-01-28T14:22:00Z"
}
```

#### PUT: Updating an Entire Resource

**Request:**
```http
PUT /v1/accounts/acc-456 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
If-Match: "b2c3d4e5f6g7"

{
  "accountName": "High Interest Savings",
  "accountType": "SAVINGS",
  "currency": "AUD",
  "status": "active"
}
```

**Response (Success):**
```http
HTTP/1.1 200 OK
Content-Type: application/json
ETag: "c3d4e5f6g7h8"

{
  "id": "acc-456",
  "accountName": "High Interest Savings",
  "accountType": "SAVINGS",
  "currency": "AUD",
  "status": "active",
  "updatedAt": "2025-01-28T15:10:00Z"
}
```

**Response (Conflict - Resource Changed):**
```http
HTTP/1.1 412 Precondition Failed
Content-Type: application/json
ETag: "z9y8x7w6v5u4"

{
  "type": "https://api.example.com/problems/precondition-failed",
  "title": "Precondition Failed",
  "status": 412,
  "detail": "The resource has been modified by another client. Please re-fetch and retry.",
  "currentETag": "z9y8x7w6v5u4"
}
```

#### PATCH: Partial Update

**Request:**
```http
PATCH /v1/accounts/acc-456 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "accountName": "Premium Savings",
  "status": "active"
}
```

**Response (Success):**
```http
HTTP/1.1 200 OK
Content-Type: application/json
ETag: "d4e5f6g7h8i9"

{
  "id": "acc-456",
  "accountName": "Premium Savings",
  "accountType": "SAVINGS",
  "currency": "AUD",
  "status": "active",
  "updatedAt": "2025-01-28T15:45:00Z"
}
```

#### DELETE: Removing a Resource

**Request:**
```http
DELETE /v1/accounts/acc-456 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Response (Success):**
```http
HTTP/1.1 204 No Content
```

**Response (Forbidden - Cannot Delete):**
```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
  "type": "https://api.example.com/problems/delete-forbidden",
  "title": "Delete Forbidden",
  "status": 403,
  "detail": "This account cannot be deleted because it has active transactions.",
  "relatedResources": [
    { "type": "Transaction", "count": 5 }
  ]
}
```

These complete examples demonstrate not just the abstract concept of each HTTP method, but the practical reality of their implementation, including the full lifecycle of authentication, validation, error handling, and state management.

### 6.5 Idempotency Keys: Making POST Operations Safe to Retry

As noted in Section 6.2, the POST method is not idempotent: submitting the same POST request multiple times may create multiple resources or trigger multiple actions. This creates a significant challenge in distributed systems where network failures are inevitable. If a client sends a POST request to create a payment but doesn't receive a response due to a network timeout, should it retry? Without additional safeguards, retrying could result in duplicate payments, duplicate orders, or other unintended side effects.

The solution to this problem is the **idempotency key pattern**. An idempotency key is a unique identifier provided by the client in the request header. The server uses this key to recognise duplicate requests and ensure that the operation is performed only once, even if the client retries the request multiple times.

#### How Idempotency Keys Work

1. **Client Generates a Unique Key:** Before making a POST request, the client generates a globally unique identifier (typically a UUID) and includes it in the request header.

2. **Server Processes and Stores Result:** When the server receives the request, it checks if it has already processed a request with the same idempotency key. If not, it performs the operation and stores the result (or at least a reference to the result) along with the idempotency key.

3. **Client Retries (If Necessary):** If the client doesn't receive a response (e.g., due to a network timeout), it retries the exact same request, including the same idempotency key.

4. **Server Returns Cached Result:** The server recognises the idempotency key, realises this is a duplicate request, and returns the previously computed result without re-executing the operation.

#### Implementation Example

**Client Request (First Attempt):**
```http
POST /v1/payments HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000

{
  "fromAccount": "acc-123",
  "toAccount": "acc-456",
  "amount": { "value": "100.00", "currency": "AUD" },
  "description": "Payment for invoice INV-789"
}
```

**Server Response (First Attempt - Success):**
```http
HTTP/1.1 201 Created
Location: /v1/payments/pay-7890
Content-Type: application/json

{
  "paymentId": "pay-7890",
  "fromAccount": "acc-123",
  "toAccount": "acc-456",
  "amount": { "value": "100.00", "currency": "AUD" },
  "status": "completed",
  "createdAt": "2025-01-28T16:05:00Z"
}
```

**Client Request (Retry After Timeout - Same Key):**
```http
POST /v1/payments HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000

{
  "fromAccount": "acc-123",
  "toAccount": "acc-456",
  "amount": { "value": "100.00", "currency": "AUD" },
  "description": "Payment for invoice INV-789"
}
```

**Server Response (Retry - Returns Original Result):**
```http
HTTP/1.1 201 Created
Location: /v1/payments/pay-7890
Content-Type: application/json
Idempotent-Replayed: true

{
  "paymentId": "pay-7890",
  "fromAccount": "acc-123",
  "toAccount": "acc-456",
  "amount": { "value": "100.00", "currency": "AUD" },
  "status": "completed",
  "createdAt": "2025-01-28T16:05:00Z"
}
```

**Note:** The server may optionally include an `Idempotent-Replayed: true` header to inform the client that this response is being returned from the idempotency cache, not from re-executing the operation.

#### Server-Side Implementation Considerations

**Storage:** The server must store the mapping between idempotency keys and results. This is typically done in a fast key-value store (e.g., Redis) or a database table. The stored data should include:
- The idempotency key
- The response status code
- The response body
- An expiration timestamp (idempotency keys should not be stored forever; 24 hours is a common retention period)

**Validation:** The server should validate that the request body associated with a given idempotency key is identical across retries. If a client sends the same idempotency key with a different request body, this indicates a client-side bug, and the server should return `400 Bad Request` with an error like `IDEMPOTENCY_KEY_MISMATCH`.

**Scope:** Idempotency keys are typically scoped per client or per user. This prevents one client from accidentally or maliciously interfering with another client's requests.

#### When to Use Idempotency Keys

Idempotency keys should be implemented for any POST operation that has significant side effects, including:
- Creating financial transactions (payments, charges, refunds, transfers)
- Creating orders or reservations
- Sending notifications (emails, SMS)
- Any operation where duplication would cause user harm or confusion

By implementing idempotency keys, API designers provide clients with a safe, reliable mechanism to retry requests without fear of unintended duplication, significantly improving the robustness and user experience of the API.

---

## 7. REST Request and Response Standards

### 7.1 JSON Payloads

#### 7.1.1 Response Envelopes: When to Wrap Your Data

An **envelope** is a wrapper object that contains your core data along with additional metadata. The fundamental principle is: **wrap only when necessary**. Unnecessary envelopes add complexity, increase payload size, and make APIs harder to consume.

📹 **See also:** [API Envelopes: More Than Just Data](../resources/API_Envelopes__More_Than_Just_Data.mp4)

**❌ Avoid Unnecessary Envelopes**

For simple resource responses, return the resource directly without wrapping:

```json
// ❌ Bad - unnecessary wrapper adds no value
{
  "data": {
    "id": "acc-123456",
    "accountName": "Everyday Access",
    "balance": {
      "amount": "1250.00",
      "currency": "AUD"
    }
  }
}

// ✅ Good - direct resource representation
{
  "id": "acc-123456",
  "accountName": "Everyday Access",
  "balance": {
    "amount": "1250.00",
    "currency": "AUD"
  }
}
```

**✅ Use Envelopes When You Need Metadata**

Use envelopes when you need to include information **alongside** the core data, such as:

1. **Pagination metadata** for collections
2. **HATEOAS links** for hypermedia APIs
3. **Request metadata** (request ID, API version, timestamps)
4. **Partial success information** for bulk operations

**Example: Collection with Pagination Metadata**

```json
{
  "data": [
    { "id": "txn-001", "amount": "50.00" },
    { "id": "txn-002", "amount": "75.00" }
  ],
  "pagination": {
    "pageSize": 20,
    "nextCursor": "eyJpZCI6InR4bi0wMDIifQ==",
    "hasMore": true
  }
}
```

**Example: Hypermedia API with Links**

```json
{
  "data": {
    "id": "acc-123456",
    "accountName": "Everyday Access",
    "balance": { "amount": "1250.00", "currency": "AUD" }
  },
  "links": {
    "self": "/v1/accounts/acc-123456",
    "transactions": "/v1/accounts/acc-123456/transactions",
    "statements": "/v1/accounts/acc-123456/statements"
  }
}
```

**Example: Request Metadata**

```json
{
  "data": { "id": "acc-123456", "status": "active" },
  "meta": {
    "requestId": "req_7a8b9c0d1e2f3g4h",
    "timestamp": "2025-01-28T14:30:00Z",
    "apiVersion": "2.1"
  }
}
```

**Consistency Rule:** If you choose to use envelopes, apply them consistently across all similar endpoints. Don't mix wrapped and unwrapped responses within the same API domain.

### 7.2 Monetary Values

Avoid floating-point for money [INT-2]. Use:

**Decimal as string (preferred):**
```json
{ "amount": "1250.00", "currency": "AUD" }
```

**Minor units as integer:**
```json
{ "amount": 125000, "currency": "AUD", "minorUnitDigits": 2 }
```

### 7.3 Field Naming

- camelCase for all fields.
- Boolean prefixes: `is`, `has`, `can` where helpful.
- ISO 8601 for dates/times [REF-3].

```json
{
  "createdAt": "2024-03-15T14:30:00Z",
  "effectiveDate": "2024-03-16",
  "isActive": true
}
```

### 7.4 Pagination

**Cursor-based (preferred):**
```http
GET /transactions?pageSize=20&cursor=eyJpZCI6MTIzfQ==
```

**Offset-based (acceptable for stable data):**
```http
GET /products?limit=20&offset=40
```

### 7.5 Filtering, Sorting, Field Selection

```http
GET /transactions?status=pending&minAmount=100      # Filtering
GET /transactions?sort=createdAt:desc               # Sorting
GET /accounts?fields=id,accountName,balance         # Sparse fieldset
```

### 7.6 HTTP Caching and Conditional Requests

HTTP caching is one of the most powerful features for API performance optimisation. When properly implemented, caching can dramatically reduce latency, decrease server load, and improve overall scalability. HTTP provides a rich set of headers specifically designed to control caching behaviour at multiple layers: the client application, intermediate proxies, and CDNs.

#### Cache-Control: The Primary Caching Directive

The `Cache-Control` header is the modern, comprehensive mechanism for specifying caching policies. It provides fine-grained control over who can cache a response and for how long.

**Common Directives:**

```http
Cache-Control: public, max-age=3600
```

• **public:** The response may be cached by any cache, including CDNs and shared proxies.
• **private:** The response is intended for a single user and should only be cached by the user's browser, not by shared caches. Use this for personalized data.
• **no-cache:** The response may be cached, but the cache must revalidate with the origin server before using the cached copy (using conditional requests with `ETag` or `Last-Modified`).
• **no-store:** The response must not be cached anywhere. Use this for sensitive data like financial transactions or personally identifiable information.
• **max-age=N:** The response is considered fresh for N seconds. After this time, it is stale and must be revalidated or re-fetched.

**Example Use Cases:**
```http
# Static public resource (e.g., API schema)
Cache-Control: public, max-age=86400

# User-specific data (e.g., account details)
Cache-Control: private, max-age=300

# Sensitive data (e.g., payment information)
Cache-Control: no-store
```

#### Conditional Requests: ETag and Last-Modified

Conditional requests allow clients to avoid re-downloading a resource if it hasn't changed since the last request. This is achieved through the `ETag` (entity tag) or `Last-Modified` headers.

**ETag (Entity Tag)**

An `ETag` is a unique identifier (typically a hash) for a specific version of a resource. When the resource changes, the `ETag` changes.

**Server Response (First Request):**
```http
HTTP/1.1 200 OK
ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"
Cache-Control: max-age=0, must-revalidate
Content-Type: application/json

{ "id": "acc-123", "accountName": "Savings", "balance": { "amount": "1000.00", "currency": "AUD" } }
```

**Client Request (Subsequent Request):**
The client includes the `If-None-Match` header with the `ETag` value it received previously.
```http
GET /v1/accounts/acc-123 HTTP/1.1
If-None-Match: "33a64df551425fcc55e4d42a148795d9f25f89d4"
```

**Server Response (If Unchanged):**
If the resource hasn't changed (i.e., the `ETag` matches), the server responds with `304 Not Modified` and an empty body, saving bandwidth.
```http
HTTP/1.1 304 Not Modified
ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"
```

**Server Response (If Changed):**
If the resource has changed, the server responds with `200 OK` and the new resource representation with a new `ETag`.

**Last-Modified and If-Modified-Since**

This is a time-based alternative to `ETag`. The server sends the `Last-Modified` timestamp of the resource, and the client includes `If-Modified-Since` in subsequent requests.

```http
# Server Response
HTTP/1.1 200 OK
Last-Modified: Tue, 15 Nov 2025 12:45:26 GMT
Cache-Control: max-age=0, must-revalidate

# Client Request
GET /v1/accounts/acc-123 HTTP/1.1
If-Modified-Since: Tue, 15 Nov 2025 12:45:26 GMT

# Server Response (If Unchanged)
HTTP/1.1 304 Not Modified
```

#### Caching Strategy by Resource Type

Different types of resources have different caching requirements. Here is a strategic approach:

| Resource Type | Caching Strategy | Example Header |
|---------------|------------------|----------------|
| **Static resources** (e.g., API schemas) | Long-lived, public | `Cache-Control: public, max-age=604800` (7 days) |
| **Frequently accessed, rarely changing** (e.g., product catalogue) | Medium-lived, public, with ETag | `Cache-Control: public, max-age=3600` + `ETag` |
| **User-specific data** (e.g., account details) | Short-lived, private | `Cache-Control: private, max-age=300` |
| **Real-time or sensitive data** (e.g., balances, transactions) | No caching | `Cache-Control: no-store` |
| **Mutable resources with optimistic locking** | No cache, but use ETag for concurrency control | `Cache-Control: no-cache` + `ETag` |

#### Using ETags for Optimistic Concurrency Control

Beyond caching, `ETag` can be used to prevent the "lost update problem" when multiple clients attempt to update the same resource simultaneously (as shown in Section 6.4 PUT examples).

**Update Flow with ETag:**
1. Client fetches the resource and receives an `ETag`.
2. Client modifies the resource locally.
3. Client sends a `PUT` or `PATCH` request with the `If-Match` header containing the original `ETag`.
4. Server checks if the resource's current `ETag` matches the one provided.
   - **If it matches:** The update is applied, and the server returns `200 OK` with a new `ETag`.
   - **If it doesn't match:** Someone else has modified the resource. The server returns `412 (Precondition Failed)`, and the client must re-fetch the latest version and re-apply their changes.

By implementing a comprehensive HTTP caching strategy, API designers can significantly improve performance and scalability while reducing operational costs—all by leveraging the built-in capabilities of the HTTP protocol.

---

## 8. REST Error Handling

### 8.1 HTTP Status Codes

| Code | Usage |
|------|-------|
| 200 | Successful GET, PUT, PATCH |
| 201 | Successful resource creation (POST) |
| 204 | Successful DELETE (no body) |
| 400 | Malformed request / validation failure |
| 401 | Authentication required |
| 403 | Authenticated but not authorised |
| 404 | Resource not found |
| 409 | Conflict (duplicate, version mismatch) |
| 422 | Business rule violation |
| 429 | Rate limit exceeded |
| 500 | Internal server error |
| 503 | Service unavailable |

### 8.2 Problem Details (RFC 7807)

All error responses should follow RFC 7807 Problem Details format. A well-designed error response should contain:

1. **HTTP Status Code:** The appropriate 4xx or 5xx status code in the response header.
2. **type:** A URI reference that identifies the problem type.
3. **title:** A short, human-readable summary of the problem type.
4. **status:** The HTTP status code.
5. **detail:** A human-readable explanation specific to this occurrence of the problem.
6. **instance:** A URI reference that identifies the specific occurrence (optional).
7. **traceId:** A unique identifier for troubleshooting (recommended).

**Basic Example:**
```json
{
  "type": "https://api.example.com/problems/insufficient-funds",
  "title": "Insufficient Funds",
  "status": 422,
  "detail": "Account acc-123456 has insufficient funds for this transaction.",
  "instance": "/payments/pay-789",
  "traceId": "abc123def456"
}
```

#### 8.2.1 Comprehensive Error Response Templates

The following templates provide production-ready error responses for common scenarios:

**400 Bad Request - Validation Error:**
```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Validation Error",
  "status": 400,
  "detail": "The request contains invalid data.",
  "errors": [
    {
      "field": "amount.value",
      "code": "INVALID_VALUE",
      "message": "Must be greater than zero",
      "rejectedValue": "-100.00"
    },
    {
      "field": "toAccount",
      "code": "REQUIRED",
      "message": "Recipient account is required"
    }
  ],
  "traceId": "req_7a8b9c0d1e2f3g4h",
  "documentation": "https://api.example.com/docs/errors/validation"
}
```

**401 Unauthorized - Authentication Required:**
```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="api.example.com"
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/authentication-required",
  "title": "Authentication Required",
  "status": 401,
  "detail": "This endpoint requires authentication. Please provide a valid access token.",
  "traceId": "req_8c9d0e1f2g3h4i5j",
  "documentation": "https://api.example.com/docs/authentication"
}
```

**403 Forbidden - Insufficient Permissions:**
```http
HTTP/1.1 403 Forbidden
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/insufficient-permissions",
  "title": "Insufficient Permissions",
  "status": 403,
  "detail": "You do not have permission to access this resource.",
  "requiredPermission": "accounts:delete",
  "currentPermissions": ["accounts:read", "accounts:update"],
  "traceId": "req_9d0e1f2g3h4i5j6k",
  "documentation": "https://api.example.com/docs/permissions"
}
```

**404 Not Found - Resource Not Found:**
```http
HTTP/1.1 404 Not Found
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/resource-not-found",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "The requested account does not exist.",
  "resourceType": "Account",
  "resourceId": "acc-12345",
  "traceId": "req_0e1f2g3h4i5j6k7l",
  "documentation": "https://api.example.com/docs/errors/not-found"
}
```

**409 Conflict - Optimistic Lock Failure:**
```http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json
ETag: "current-version-456"

{
  "type": "https://api.example.com/problems/optimistic-lock-failure",
  "title": "Optimistic Lock Failure",
  "status": 409,
  "detail": "The resource has been modified by another client since you last retrieved it.",
  "currentVersion": "current-version-456",
  "providedVersion": "old-version-123",
  "traceId": "req_1f2g3h4i5j6k7l8m",
  "documentation": "https://api.example.com/docs/concurrency"
}
```

**429 Too Many Requests - Rate Limit Exceeded:**
```http
HTTP/1.1 429 Too Many Requests
Retry-After: 3600
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1672531200
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/rate-limit-exceeded",
  "title": "Rate Limit Exceeded",
  "status": 429,
  "detail": "You have exceeded your rate limit of 1000 requests per hour.",
  "limit": 1000,
  "window": "1 hour",
  "retryAfter": 3600,
  "traceId": "req_2g3h4i5j6k7l8m9n",
  "documentation": "https://api.example.com/docs/rate-limits"
}
```

**500 Internal Server Error:**
```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/internal-server-error",
  "title": "Internal Server Error",
  "status": 500,
  "detail": "An unexpected error occurred. Our team has been notified and is investigating.",
  "traceId": "req_3h4i5j6k7l8m9n0o",
  "documentation": "https://api.example.com/docs/support"
}
```

**Critical Note on Server Errors:** Never expose internal implementation details (such as stack traces, database error messages, or file paths) in production error responses. These details are valuable to attackers and confusing to legitimate developers. Log the full error details internally and provide only a generic message and trace ID to the client.

### 8.3 Validation Errors

Return all errors in a single response:

```json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Validation Error",
  "status": 400,
  "errors": [
    { "field": "amount", "code": "INVALID_VALUE", "message": "Must be greater than zero" },
    { "field": "toAccount", "code": "REQUIRED", "message": "Recipient account is required" }
  ]
}
```

### 8.4 Concurrency Control

Use optimistic locking with `ETag` / `If-Match`:

```http
GET /accounts/acc-123
ETag: "v3"

PUT /accounts/acc-123
If-Match: "v3"
```

Return `409 Conflict` on version mismatch.

---

## 9. REST Versioning

### 9.1 URI Path Versioning

```http
GET /v1/accounts/{accountId}
GET /v2/accounts/{accountId}
```

### 9.2 Change Classification

**Non-breaking (no new version):**
- Adding optional response fields
- Adding optional query parameters
- Adding new endpoints

**Breaking (requires new version):**
- Removing/renaming fields
- Changing field types
- Changing URI structure
- Changing authentication

### 9.3 Deprecation

1. Announce 6+ months before removal.
2. Add `Deprecation: true` header.
3. Add `Sunset` header with removal date.
4. Provide migration documentation.

```http
Deprecation: true
Sunset: Sat, 01 Mar 2025 00:00:00 GMT
```

---

# Part 3: GraphQL API Design

---

## 10. GraphQL Fundamentals

### 10.1 Core Concepts

GraphQL is a query language and runtime providing:

- **Schema:** Strongly-typed contract defining available data and operations.
- **Queries:** Read operations; clients request exactly what they need.
- **Mutations:** Write operations; modify data and return results.
- **Subscriptions:** Real-time updates via persistent connections.

### 10.2 When GraphQL Excels

- Frontend applications needing flexible data retrieval.
- Aggregating data from multiple sources (BFF pattern).
- Reducing over-fetching/under-fetching problems.
- Rapid UI iteration without backend changes.

### 10.3 Single Endpoint

Unlike REST, GraphQL uses a single endpoint:

```http
POST /graphql
Content-Type: application/json

{
  "query": "query { account(id: \"acc-123\") { accountName balance } }",
  "variables": {}
}
```

---

## 11. GraphQL Schema Design

### 11.1 Schema-First Development

Design the schema before implementation:

```graphql
type Query {
  account(id: ID!): Account
  accounts(filter: AccountFilter, first: Int, after: String): AccountConnection!
}

type Mutation {
  createAccount(input: CreateAccountInput!): CreateAccountPayload!
  transferFunds(input: TransferFundsInput!): TransferFundsPayload!
}

type Subscription {
  transactionCreated(accountId: ID!): Transaction!
}
```

### 11.2 Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Types | PascalCase | `Account`, `Transaction` |
| Fields | camelCase | `accountName`, `createdAt` |
| Enums | PascalCase type, SCREAMING_SNAKE values | `AccountType.SAVINGS` |
| Inputs | PascalCase + `Input` suffix | `CreateAccountInput` |
| Payloads | PascalCase + `Payload` suffix | `CreateAccountPayload` |

### 11.3 Type Design

```graphql
scalar DateTime    # ISO 8601
scalar Date        # ISO 8601 date only
scalar Money       # Decimal string
scalar UUID

type Account {
  id: ID!
  accountName: String!
  accountType: AccountType!
  balance: Money!
  currency: Currency!
  createdAt: DateTime!
  isActive: Boolean!
  owner: Customer!
  transactions(first: Int, after: String): TransactionConnection!
}

enum AccountType {
  EVERYDAY
  SAVINGS
  TERM_DEPOSIT
}

enum Currency {
  AUD
  USD
  NZD
}
```

### 11.4 Nullability

Be intentional:

```graphql
type Account {
  id: ID!               # Always present (non-null)
  accountName: String!  # Always present
  nickname: String      # Optional (nullable)
  closedAt: DateTime    # Null if open
}
```

### 11.5 Connections (Relay Pagination)

Use the Relay Connection specification for lists:

```graphql
type Query {
  transactions(accountId: ID!, first: Int, after: String): TransactionConnection!
}

type TransactionConnection {
  edges: [TransactionEdge!]!
  pageInfo: PageInfo!
  totalCount: Int
}

type TransactionEdge {
  node: Transaction!
  cursor: String!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}
```

### 11.6 Input Types

Dedicated input types for mutations:

```graphql
input CreateAccountInput {
  accountName: String!
  accountType: AccountType!
  initialDeposit: Money
  currency: Currency = AUD
}

input TransferFundsInput {
  fromAccountId: ID!
  toAccountId: ID!
  amount: Money!
  reference: String
  idempotencyKey: String!  # Required for idempotency
}
```

---

## 12. GraphQL Operations

### 12.1 Queries

Queries must be side-effect free:

```graphql
type Query {
  # Single resource
  account(id: ID!): Account
  
  # List with filtering
  accounts(filter: AccountFilter, first: Int, after: String): AccountConnection!
  
  # Search
  searchAccounts(query: String!, first: Int): AccountConnection!
  
  # Current context
  me: User!
}

input AccountFilter {
  accountType: AccountType
  isActive: Boolean
  minBalance: Money
}
```

### 12.2 Mutations

Follow the Input/Payload pattern:

```graphql
type Mutation {
  createAccount(input: CreateAccountInput!): CreateAccountPayload!
  transferFunds(input: TransferFundsInput!): TransferFundsPayload!
}

type CreateAccountPayload {
  account: Account
  errors: [UserError!]!
}

type UserError {
  field: [String!]    # Path to problematic field
  code: String!       # Machine-readable code
  message: String!    # Human-readable message
}
```

### 12.3 Subscriptions

For real-time updates:

```graphql
type Subscription {
  transactionCreated(accountId: ID!): Transaction!
  accountBalanceChanged(accountId: ID!): Account!
}
```

**Guidelines:**
- Require authentication.
- Implement authorisation per event.
- Consider connection limits.
- Use for genuine real-time needs.

---

## 13. GraphQL Error Handling

### 13.1 Error Categories

1. **Request errors:** Syntax, validation (top-level `errors`).
2. **Field errors:** Resolver failures (partial data with errors).
3. **Business errors:** Domain violations (in mutation payloads).

### 13.2 Top-Level Errors

For request-level failures:

```json
{
  "errors": [
    {
      "message": "Field 'acccount' not found on type 'Query'",
      "locations": [{ "line": 2, "column": 3 }],
      "extensions": {
        "code": "GRAPHQL_VALIDATION_FAILED"
      }
    }
  ]
}
```

### 13.3 Business Errors in Payloads

Return domain errors in mutation payloads, not top-level:

```json
{
  "data": {
    "transferFunds": {
      "transfer": null,
      "errors": [
        {
          "field": ["input", "fromAccountId"],
          "code": "INSUFFICIENT_FUNDS",
          "message": "Account has insufficient funds."
        }
      ]
    }
  }
}
```

### 13.4 Error Extensions

Include trace context:

```json
{
  "errors": [
    {
      "message": "Not authorised",
      "path": ["account", "balance"],
      "extensions": {
        "code": "FORBIDDEN",
        "traceId": "abc123def456"
      }
    }
  ]
}
```

---

## 14. GraphQL Performance and Security

### 14.1 Query Complexity Limits

Assign costs and enforce limits:

```graphql
type Account {
  id: ID!                                    # Cost: 0
  transactions(first: Int): [Transaction!]!  # Cost: first × 10
}
```

- Set maximum complexity (e.g., 1000).
- Reject exceeding queries before execution.

### 14.2 Depth Limiting

Prevent deeply nested queries:

```graphql
# This might exceed depth limit (e.g., max 7-10)
query {
  account {           # 1
    transactions {    # 2
      merchant {      # 3
        accounts {    # 4
          ...         # continues
        }
      }
    }
  }
}
```

### 14.3 Rate Limiting

Apply at multiple levels:
- Requests per minute per client.
- Complexity points per time window.

### 14.4 Field-Level Authorisation

```graphql
type Account {
  id: ID!
  accountName: String!
  balance: Money! @auth(requires: ACCOUNT_OWNER)
  taxFileNumber: String @auth(requires: ADMIN)
}
```

### 14.5 N+1 Prevention

Use DataLoader for batching:

```javascript
// Bad: N+1 queries
const resolvers = {
  Account: {
    owner: (account) => db.users.findById(account.ownerId)
  }
};

// Good: Batched
const userLoader = new DataLoader(ids => db.users.findByIds(ids));
const resolvers = {
  Account: {
    owner: (account) => userLoader.load(account.ownerId)
  }
};
```

### 14.6 Persisted Queries

For production security:

```http
POST /graphql
Content-Type: application/json

{
  "extensions": {
    "persistedQuery": {
      "version": 1,
      "sha256Hash": "abc123..."
    }
  },
  "variables": { "accountId": "123" }
}
```

Benefits: Reduced bandwidth, query whitelisting, prevents arbitrary queries.

---

## 15. GraphQL Versioning and Evolution

### 15.1 Versionless Evolution

GraphQL favours continuous evolution over versioning:

- Add new fields and types freely.
- Deprecate rather than remove.
- Never change field semantics.

### 15.2 Deprecation

Use the `@deprecated` directive:

```graphql
type Account {
  id: ID!
  name: String! @deprecated(reason: "Use accountName instead")
  accountName: String!
}
```

### 15.3 Breaking Changes

Avoid, but when necessary:
- Provide long deprecation period (6+ months).
- Communicate directly with known consumers.
- Consider schema versioning as last resort (`/graphql/v2`).

---

# Part 4: gRPC API Design

---

## 16. gRPC Fundamentals

### 16.1 Core Concepts

gRPC is a high-performance RPC framework using:

- **Protocol Buffers:** Binary serialisation format and IDL.
- **HTTP/2:** Multiplexed, bidirectional transport.
- **Code Generation:** Type-safe clients and servers in multiple languages.
- **Streaming:** Native support for all streaming patterns.

### 16.2 When gRPC Excels

- High-throughput, low-latency service communication.
- Microservices in controlled (internal) environments.
- Streaming data (real-time feeds, bidirectional).
- Polyglot environments with strong typing requirements.

### 16.3 Communication Patterns

| Pattern | Description | Use Case |
|---------|-------------|----------|
| Unary | Request → Response | Standard queries, commands |
| Server streaming | Request → Stream of responses | Real-time feeds, large results |
| Client streaming | Stream of requests → Response | Bulk uploads, aggregation |
| Bidirectional | Stream ↔ Stream | Chat, real-time collaboration |

---

## 17. gRPC Service Design

### 17.1 Proto-First Development

Design `.proto` before implementation:

```protobuf
syntax = "proto3";

package company.accounts.v1;

option go_package = "github.com/yourorg/accounts/v1;accountsv1";
option java_package = "com.example.accounts.v1";
option java_multiple_files = true;

import "google/protobuf/timestamp.proto";
import "google/protobuf/empty.proto";

service AccountService {
  rpc GetAccount(GetAccountRequest) returns (Account);
  rpc ListAccounts(ListAccountsRequest) returns (ListAccountsResponse);
  rpc CreateAccount(CreateAccountRequest) returns (Account);
  rpc WatchTransactions(WatchTransactionsRequest) returns (stream Transaction);
}
```

### 17.2 Package Naming

Use reverse domain with version:

```protobuf
package company.accounts.v1;
package company.payments.v1;
package company.customers.v2;
```

### 17.3 Service Naming

- PascalCase for service names.
- Name after primary resource.
- Version in package, not service name.

```protobuf
// Good
service AccountService { ... }
service PaymentService { ... }

// Avoid
service AccountServiceV1 { ... }   // Version in package
service AccountsService { ... }    // Don't pluralise
```

### 17.4 Method Naming

Verb-noun format with dedicated request/response messages:

```protobuf
service AccountService {
  rpc GetAccount(GetAccountRequest) returns (Account);
  rpc ListAccounts(ListAccountsRequest) returns (ListAccountsResponse);
  rpc CreateAccount(CreateAccountRequest) returns (Account);
  rpc UpdateAccount(UpdateAccountRequest) returns (Account);
  rpc DeleteAccount(DeleteAccountRequest) returns (google.protobuf.Empty);
  rpc WatchTransactions(WatchTransactionsRequest) returns (stream Transaction);
}
```

---

## 18. gRPC Message Design

### 18.1 Field Naming

Use snake_case (Proto3 convention):

```protobuf
message Account {
  string account_id = 1;
  string account_name = 2;
  AccountType account_type = 3;
  Money balance = 4;
  google.protobuf.Timestamp created_at = 5;
  bool is_active = 6;
}
```

### 18.2 Field Numbers

- 1–15: One byte (use for frequent fields).
- 16–2047: Two bytes.
- Never reuse numbers; reserve removed ones.

```protobuf
message Account {
  string account_id = 1;        // Frequent
  string account_name = 2;      // Frequent
  
  reserved 4, 5;                 // Previously removed
  reserved "old_field";
  
  Money balance = 16;           // Less frequent
}
```

### 18.3 Well-Known Types

Use Google's standard types:

```protobuf
import "google/protobuf/timestamp.proto";
import "google/protobuf/duration.proto";
import "google/protobuf/empty.proto";
import "google/protobuf/field_mask.proto";
import "google/protobuf/wrappers.proto";

message Account {
  google.protobuf.Timestamp created_at = 1;
  google.protobuf.Duration timeout = 2;
  google.protobuf.StringValue nickname = 3;  // Nullable string
}

message UpdateAccountRequest {
  string account_id = 1;
  Account account = 2;
  google.protobuf.FieldMask update_mask = 3;  // Partial updates
}
```

### 18.4 Monetary Values

```protobuf
message Money {
  int64 units = 1;          // Minor units (cents)
  int32 precision = 2;      // Decimal places
  string currency_code = 3; // ISO 4217
}

// $1,250.00 AUD = { units: 125000, precision: 2, currency_code: "AUD" }
```

### 18.5 Enums

Always include unspecified zero value:

```protobuf
enum AccountType {
  ACCOUNT_TYPE_UNSPECIFIED = 0;
  ACCOUNT_TYPE_EVERYDAY = 1;
  ACCOUNT_TYPE_SAVINGS = 2;
  ACCOUNT_TYPE_TERM_DEPOSIT = 3;
}
```

### 18.6 Pagination

Page token pattern:

```protobuf
message ListAccountsRequest {
  int32 page_size = 1;      // Default: 20, max: 100
  string page_token = 2;    // From previous response
  AccountFilter filter = 3;
}

message ListAccountsResponse {
  repeated Account accounts = 1;
  string next_page_token = 2;  // Empty if no more
  int32 total_count = 3;
}
```

---

## 19. gRPC Error Handling

### 19.1 Standard Status Codes

| Code | Name | HTTP Equiv | Usage |
|------|------|------------|-------|
| 0 | OK | 200 | Success |
| 1 | CANCELLED | 499 | Client cancelled |
| 3 | INVALID_ARGUMENT | 400 | Bad request |
| 5 | NOT_FOUND | 404 | Resource not found |
| 6 | ALREADY_EXISTS | 409 | Duplicate |
| 7 | PERMISSION_DENIED | 403 | Not authorised |
| 8 | RESOURCE_EXHAUSTED | 429 | Rate limited |
| 10 | ABORTED | 409 | Concurrency conflict |
| 13 | INTERNAL | 500 | Server error |
| 14 | UNAVAILABLE | 503 | Service down |
| 16 | UNAUTHENTICATED | 401 | Auth required |

### 19.2 Rich Error Details

Use Google's error model:

```protobuf
import "google/rpc/status.proto";
import "google/rpc/error_details.proto";
```

**Validation errors:**
```protobuf
google.rpc.BadRequest {
  field_violations: [
    { field: "amount", description: "Must be positive" }
  ]
}
```

**Retry guidance:**
```protobuf
google.rpc.RetryInfo {
  retry_delay: { seconds: 30 }
}
```

### 19.3 Error Handling Example (Go)

```go
import (
    "google.golang.org/grpc/codes"
    "google.golang.org/grpc/status"
    "google.golang.org/genproto/googleapis/rpc/errdetails"
)

func (s *server) GetAccount(ctx context.Context, req *pb.GetAccountRequest) (*pb.Account, error) {
    if req.AccountId == "" {
        st := status.New(codes.InvalidArgument, "account_id required")
        br := &errdetails.BadRequest{
            FieldViolations: []*errdetails.BadRequest_FieldViolation{
                {Field: "account_id", Description: "Cannot be empty"},
            },
        }
        st, _ = st.WithDetails(br)
        return nil, st.Err()
    }
    
    account, err := s.repo.FindByID(ctx, req.AccountId)
    if errors.Is(err, ErrNotFound) {
        return nil, status.Errorf(codes.NotFound, "account %s not found", req.AccountId)
    }
    return account, nil
}
```

---

## 20. gRPC Streaming Patterns

### 20.1 Server Streaming

Push real-time updates:

```protobuf
service TransactionService {
  rpc WatchTransactions(WatchRequest) returns (stream Transaction);
}

message WatchRequest {
  string account_id = 1;
  google.protobuf.Timestamp since = 2;  // Replay from timestamp
}
```

### 20.2 Client Streaming

Bulk operations:

```protobuf
service AccountService {
  rpc BatchCreateAccounts(stream CreateAccountRequest) returns (BatchCreateResponse);
}

message BatchCreateResponse {
  int32 created_count = 1;
  int32 failed_count = 2;
  repeated BatchError errors = 3;
}
```

### 20.3 Bidirectional Streaming

Interactive communication:

```protobuf
service ChatService {
  rpc Chat(stream ChatMessage) returns (stream ChatMessage);
}
```

### 20.4 Streaming Best Practices

- Implement flow control and backpressure.
- Configure keepalive pings for long-lived streams.
- Handle disconnection and resumption gracefully.
- Set appropriate deadlines even for streams.

---

## 21. gRPC Versioning

### 21.1 Package Versioning

Version in package name:

```protobuf
package company.accounts.v1;  // Current
package company.accounts.v2;  // New major version
```

### 21.2 Backwards Compatibility

**Safe changes:**
- Adding new fields (use new field numbers).
- Adding new methods to services.
- Adding new enum values.

**Breaking changes:**
- Removing fields or methods.
- Changing field types.
- Renaming fields.
- Changing field numbers.

### 21.3 Migration Strategy

1. Add new version package.
2. Implement both versions.
3. Migrate consumers.
4. Deprecate old version.
5. Remove after migration complete.

---

# Part 5: Cross-Cutting Concerns

---

## 22. Security

### 22.1 Authentication

All APIs require authentication [REF-4][REF-5][INT-4]. This section provides comprehensive guidance on authentication mechanisms and best practices.

#### 22.1.1 Authentication vs Authorisation

It is critical to understand that authentication and authorisation are distinct but complementary concepts:

• **Authentication** answers: "Who are you?" It verifies the identity of the client making the request through credentials like API keys, tokens, or certificates.

• **Authorisation** answers: "What are you allowed to do?" Once identity is established, authorisation determines whether that client has permission to perform the requested operation on the specified resource.

An API must implement both mechanisms. A properly authenticated user should still receive a `403 Forbidden` response if they attempt an action they are not authorised to perform.

#### 22.1.2 HTTP Status Codes

| Status Code | Meaning | Use Case |
|-------------|---------|----------|
| **401 (Unauthorized)** | Authentication required and has failed or not provided | Client did not provide credentials, or credentials were invalid. Response should include `WWW-Authenticate` header. |
| **403 (Forbidden)** | Client's identity is known, but lacks permission | Authenticated user does not have sufficient privileges. Re-authenticating will not help. |

#### 22.1.3 Authentication Mechanisms by API Style

| Style | Mechanism |
|-------|-----------|
| REST | OAuth 2.0 Bearer token, API Keys, mTLS |
| GraphQL | OAuth 2.0 Bearer token (HTTP header) |
| gRPC | mTLS, OAuth 2.0 token (metadata), JWT |

**REST - Bearer Token Example:**
```http
GET /v1/accounts/acc-123 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**REST - API Key Example:**
```http
GET /v1/accounts/acc-123 HTTP/1.1
Host: api.example.com
X-API-Key: 7a8b9c0d1e2f3g4h5i6j7k8l9m0n1o2p
```

**gRPC metadata example:**
```go
// Client
md := metadata.Pairs("authorization", "Bearer "+token)
ctx := metadata.NewOutgoingContext(context.Background(), md)
response, err := client.GetAccount(ctx, request)

// Server
md, _ := metadata.FromIncomingContext(ctx)
token := md.Get("authorization")[0]
```

#### 22.1.4 API Keys

**Use Cases:** API keys are appropriate for server-to-server communication, particularly when the consumer is a known, trusted partner or internal service.

**Trade-offs:** API keys are simple to implement but offer limited security. They do not inherently support expiration, scopes, or user-specific permissions. If an API key is compromised, it must be manually revoked and replaced. Never embed API keys in client-side code (e.g., mobile apps or web browsers) where they can be easily extracted.

#### 22.1.5 Bearer Tokens (OAuth 2.0 and JWT)

Bearer tokens are the industry standard for securing modern APIs, especially those accessed by third-party applications on behalf of users. The most common implementation is **OAuth 2.0**, which defines a framework for issuing time-limited access tokens. These tokens are often implemented as **JSON Web Tokens (JWTs)**, which are self-contained, cryptographically signed tokens that carry claims about the user's identity and permissions.

**OAuth 2.0 Flow (Simplified):**
1. Client application requests authorisation from the user
2. User grants permission via an authorisation server
3. Authorisation server issues an access token to the client
4. Client includes this token in the `Authorization` header of every API request
5. API validates the token and processes the request if valid and user is authorised

**Use Cases:** Bearer tokens are ideal for APIs that serve web and mobile applications, particularly when users are granting third-party applications limited access to their data.

**Trade-offs:** Bearer tokens are more complex to implement but provide robust security features including expiration, scopes (fine-grained permissions), and the ability to revoke tokens without changing user passwords. JWTs allow the API to validate tokens without a database lookup, as the token itself contains the user's identity and permissions.

#### 22.1.6 Mutual TLS (mTLS)

Mutual TLS is an advanced authentication mechanism where both the client and server present X.509 certificates to prove their identity. This provides strong, cryptographic authentication.

**Use Cases:** mTLS is primarily used in high-security environments, such as financial systems, healthcare APIs, or microservice-to-microservice communication within a zero-trust architecture.

**Trade-offs:** mTLS provides the strongest authentication but is complex to implement and manage, requiring a Public Key Infrastructure (PKI) for certificate issuance and revocation.

#### 22.1.7 Best Practices

1. **Always Use HTTPS:** All authentication credentials must be transmitted over HTTPS (TLS). Sending credentials over unencrypted HTTP is a critical security vulnerability.

2. **Store Tokens Securely:** In web applications, avoid storing tokens in localStorage (vulnerable to XSS attacks); use httpOnly cookies where possible. In mobile apps, use the platform's secure storage mechanisms (e.g., Keychain on iOS, Keystore on Android).

3. **Implement Token Expiration:** Access tokens should have a limited lifetime (e.g., 1 hour). Use refresh tokens to obtain new access tokens without requiring the user to re-authenticate.

4. **Use Scopes for Fine-Grained Authorisation:** OAuth 2.0 scopes allow you to define specific permissions (e.g., `read:accounts`, `write:payments`). Request only the minimum scopes necessary for a given operation.

5. **Rotate and Revoke Compromised Credentials:** Have a process in place to quickly revoke and rotate API keys or tokens if a security breach is suspected.

### 22.2 Authorisation

Implement at API layer, not just network [INT-4]:

| Style | Approach |
|-------|----------|
| REST | Per-resource, per-operation |
| GraphQL | Field-level in resolvers |
| gRPC | Interceptors for method-level |

### 22.3 Data Sensitivity

- Never expose sensitive data in URLs or logs.
- Apply field-level redaction [INT-2].
- Implement field-level access control where needed.

### 22.4 Transport Security

- TLS 1.2+ required for all styles [REF-6].
- gRPC requires HTTP/2 with TLS in production.
- Reject unencrypted connections.

### 22.5 Cross-Origin Resource Sharing (CORS)

REST APIs consumed by web browsers must implement a CORS policy to control which domains are permitted to make requests. Without CORS, the browser's same-origin policy will block cross-domain requests.

**How CORS Works:**
1. Browser sends a preflight `OPTIONS` request before the actual request
2. API responds with headers indicating which origins, methods, and headers are allowed
3. If origin is permitted, browser proceeds with the actual request

**Key CORS Headers:**
```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 86400
```

**Security Warning:** Never use `Access-Control-Allow-Origin: *` for APIs that require authentication. This wildcard allows any website to make authenticated requests on behalf of a logged-in user, creating a severe security vulnerability. Always specify exact allowed origins.

### 22.6 Rate Limiting and Throttling

Rate limiting restricts the number of requests a client can make within a given time window. This protects the API from abuse, including denial-of-service (DoS) attacks, brute-force attacks, and excessive consumption of resources.

**Implementation:** Track requests per client (identified by API key, IP address, or user ID) and enforce limits such as "1000 requests per hour per user."

**HTTP Headers for Rate Limiting:**
```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 247
X-RateLimit-Reset: 1672531200
```

**Status Code:** When a client exceeds the rate limit, return `429 (Too Many Requests)` with a `Retry-After` header indicating when the client can retry (see Section 8.2.1 for complete example).

### 22.7 Input Validation and Sanitization

Every piece of data sent by the client must be treated as untrusted. Rigorous input validation is the first line of defence against injection attacks, including SQL injection, NoSQL injection, and cross-site scripting (XSS).

**Validation Rules:**
• **Type Validation:** Ensure fields are of the expected data type (e.g., integers, strings, email addresses)
• **Range Validation:** Check that numeric values fall within acceptable ranges and that strings do not exceed maximum lengths
• **Format Validation:** Use regular expressions or parsing libraries to validate structured data like email addresses, phone numbers, and dates
• **Whitelist, Don't Blacklist:** Define what is allowed rather than trying to enumerate all possible malicious inputs

**Example:** When accepting a `paymentAmount` field, validate that it is a positive decimal within a reasonable range (e.g., 0.01-1000000.00), not just that it is "not empty."

**SQL Injection Prevention:** Always use parameterized queries or prepared statements. Never concatenate user input directly into SQL strings.

### 22.8 Security Headers

Modern APIs should include security-related HTTP headers in responses to provide an additional layer of defence, particularly when the API is consumed by web browsers.

**Recommended Headers:**
```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'self'
```

• **Strict-Transport-Security (HSTS):** Forces browsers to use HTTPS for all future requests to the domain
• **X-Content-Type-Options:** Prevents browsers from MIME-sniffing a response away from the declared content type
• **X-Frame-Options:** Prevents the API's responses from being embedded in iframes, mitigating clickjacking attacks
• **Content-Security-Policy:** Controls which resources the browser is allowed to load

### 22.9 Logging, Monitoring, and Anomaly Detection

Security is not a "set it and forget it" concern. Implement comprehensive logging and monitoring to detect and respond to suspicious activity.

**What to Log:**
• All authentication attempts (both successful and failed)
• Access to sensitive resources
• Rate limit violations
• Unexpected error patterns (e.g., a surge in 400 or 500 errors)
• Changes to critical data

**What NOT to Log:** Never log sensitive information such as passwords, full credit card numbers, or authentication tokens.

**Anomaly Detection:** Use automated tools to identify unusual patterns, such as a sudden spike in traffic from a single IP address or repeated failed authentication attempts, which may indicate an attack in progress.

---

## 23. Documentation

### 23.1 Contract Specifications

| Style | Format |
|-------|--------|
| REST | OpenAPI 3.x |
| GraphQL | SDL with descriptions |
| gRPC | .proto with comments |

### 23.2 Documentation Requirements

All APIs must document:
- Purpose and overview.
- Authentication requirements.
- All operations with descriptions.
- Request/response examples.
- Error scenarios and codes.
- Rate limiting.
- Deprecation notices.

### 23.3 REST (OpenAPI)

```yaml
paths:
  /accounts/{accountId}:
    get:
      summary: Get account by ID
      description: Retrieves account details.
      responses:
        '200':
          description: Account found
```

### 23.4 GraphQL (SDL)

```graphql
"""
A bank account belonging to a customer.
"""
type Account {
  """Unique identifier."""
  id: ID!
  
  """Current balance. Requires ACCOUNT_OWNER permission."""
  balance: Money! @auth(requires: ACCOUNT_OWNER)
}
```

### 23.5 gRPC (Proto)

```protobuf
// AccountService provides operations for managing bank accounts.
service AccountService {
  // GetAccount retrieves a single account by ID.
  // Returns NOT_FOUND if the account does not exist.
  rpc GetAccount(GetAccountRequest) returns (Account);
}
```

---

## 24. Observability and Operations

### 24.1 Correlation and Tracing

All styles must support distributed tracing [INT-3]:

| Style | Mechanism |
|-------|-----------|
| REST | `X-Request-ID` or `traceparent` header |
| GraphQL | HTTP headers (same as REST) |
| gRPC | Metadata: `x-request-id`, OpenTelemetry |

### 24.2 Logging

Consistent structured logging:

```json
{
  "timestamp": "2024-03-15T14:30:00.123Z",
  "level": "INFO",
  "service": "accounts-api",
  "protocol": "grpc",
  "method": "GetAccount",
  "traceId": "abc123def456",
  "duration_ms": 45,
  "status": "OK"
}
```

Never log sensitive data.

### 24.3 Metrics

Standard metrics for all styles:
- Request rate by method/operation.
- Error rate by status/code.
- Latency percentiles (p50, p95, p99).
- Active connections (streaming, gRPC).

### 24.4 Health Checks

| Style | Endpoint |
|-------|----------|
| REST | `GET /health` |
| GraphQL | `GET /health` or health query |
| gRPC | gRPC Health Checking Protocol |

---

## 25. API Lifecycle and Ownership

### 25.1 Ownership

Every API must have an owning team [INT-5] responsible for:
- Reliability and performance.
- Documentation currency.
- Versioning and deprecations.
- Incident response.

### 25.2 Lifecycle States

| State | Description |
|-------|-------------|
| **Experimental** | Early access; may change without notice |
| **Stable** | Production-ready; versioning policy applies |
| **Deprecated** | Available but sunset date published |
| **Retired** | No longer available |

### 25.3 Versioning Summary

| Style | Strategy |
|-------|----------|
| REST | URI path (`/v1/`, `/v2/`) |
| GraphQL | Schema evolution; `@deprecated` directive |
| gRPC | Package version (`package x.v1;`) |

---

# Appendices

---

## Appendix A: REST Quick Reference

### Standard Endpoints

```http
GET    /v1/accounts                    # List
POST   /v1/accounts                    # Create
GET    /v1/accounts/{id}               # Get
PUT    /v1/accounts/{id}               # Replace
PATCH  /v1/accounts/{id}               # Update
DELETE /v1/accounts/{id}               # Delete
```

### Standard Headers

```http
Content-Type: application/json
Accept: application/json
Authorization: Bearer {token}
Idempotency-Key: {uuid}
X-Request-ID: {uuid}
```

### Query Parameters

```
pageSize, cursor, sort, fields
```

---

## Appendix B: GraphQL Quick Reference

### Query

```graphql
query GetAccount($id: ID!) {
  account(id: $id) {
    id
    accountName
    balance
    transactions(first: 10) {
      edges { node { id amount } }
      pageInfo { hasNextPage endCursor }
    }
  }
}
```

### Mutation

```graphql
mutation Transfer($input: TransferFundsInput!) {
  transferFunds(input: $input) {
    transfer { id status }
    errors { field code message }
  }
}
```

---

## Appendix C: gRPC Quick Reference

### Proto Structure

```protobuf
syntax = "proto3";
package company.accounts.v1;

service AccountService {
  rpc GetAccount(GetAccountRequest) returns (Account);
  rpc ListAccounts(ListAccountsRequest) returns (ListAccountsResponse);
  rpc WatchTransactions(WatchRequest) returns (stream Transaction);
}

message GetAccountRequest {
  string account_id = 1;
}

message Account {
  string account_id = 1;
  string account_name = 2;
  Money balance = 3;
}
```

### Status Code Mapping

| gRPC | HTTP |
|------|------|
| OK (0) | 200 |
| INVALID_ARGUMENT (3) | 400 |
| NOT_FOUND (5) | 404 |
| PERMISSION_DENIED (7) | 403 |
| UNAUTHENTICATED (16) | 401 |
| INTERNAL (13) | 500 |

---

## Appendix D: Protocol Comparison Matrix

| Concern | REST | GraphQL | gRPC |
|---------|------|---------|------|
| **Contract** | OpenAPI | SDL | .proto |
| **Transport** | HTTP/1.1+ | HTTP/1.1+ | HTTP/2 |
| **Format** | JSON | JSON | Protobuf |
| **Versioning** | URI path | Evolution | Package |
| **Pagination** | Query params | Connections | Page token |
| **Errors** | RFC 7807 | Errors + payloads | Status codes |
| **Auth** | Bearer header | Bearer header | Metadata |
| **Trace** | X-Request-ID | X-Request-ID | Metadata |
| **Health** | GET /health | GET /health | Health protocol |
| **Streaming** | SSE/WebSocket | Subscriptions | Native |
| **Browser** | Native | Native | grpc-web |
| **Codegen** | Optional | Optional | Required |

---

## References and Citations

### External References

- **[REF-1]** RFC 7231 – HTTP/1.1 Semantics and Content
- **[REF-2]** RFC 7807 – Problem Details for HTTP APIs
- **[REF-3]** ISO 8601 – Date and time format
- **[REF-4]** RFC 6749 – OAuth 2.0 Authorisation Framework
- **[REF-5]** RFC 6750 – OAuth 2.0 Bearer Token Usage
- **[REF-6]** RFC 5246 – TLS Protocol Version 1.2
- **[REF-7]** OpenAPI Specification 3.x
- **[REF-8]** Protocol Buffers Language Guide (proto3)
- **[REF-9]** gRPC Status Codes
- **[REF-10]** GraphQL Specification
- **[REF-11]** Relay Cursor Connections Specification

### Internal References

- **[INT-1]** REST API Design Guidelines
- **[INT-2]** Data Classification Standard
- **[INT-3]** Logging and Observability Standard
- **[INT-4]** API Security Standard
- **[INT-5]** API Ownership and Lifecycle Policy
- **[INT-6]** API Development Practices and Tooling

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | YYYY-MM-DD | [Author] | Initial release (REST only) |
| 2.0 | YYYY-MM-DD | [Author] | Added GraphQL and gRPC; protocol selection guide |
