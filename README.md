# API Development Standards

**Last Updated:** 2026-01-28
**Version:** 2.0

---

## Overview

This documentation provides comprehensive API development standards combining:
- **BIAN-aligned architecture** for banking domain APIs
- **General API design principles** for REST, GraphQL, and gRPC
- **Development practices** using the Three Musketeers pattern
- **Language-specific guidance** for Next.js, Python, Go, and C#

---

## Quick Start

**New to our API standards?** Start here:

1. Read [Strategy & Governance](./01-strategy-and-governance.md) for BIAN fundamentals and decision frameworks
2. Review [API Design Principles](./02-api-design-principles.md) for REST/GraphQL/gRPC best practices
3. Check [Development Practices](./03-api-development-practices.md) for build, test, and deployment standards
4. Consult [Tooling Matrix](./04-tooling-matrix.md) for approved tools and frameworks
5. Reference your [language-specific guide](./language-guides/) for implementation details

---

## Core Documentation

### [1. Strategy & Governance](./01-strategy-and-governance.md)
**BIAN-aligned foundations for API architecture**

- **Design-First Mandate:** Schema before code (OpenAPI/Protobuf/AsyncAPI)
- **Decision Matrix:** When to use REST/gRPC/GraphQL/Events
- **Maturity Levels:** Richardson + BIAN compliance levels
- **BIAN Service Landscape:** Overview and lookup process

**Key Topics:**
- Contract-first development (OpenAPI, Protobuf, JSON Schema)
- Architectural style selection (REST vs gRPC vs GraphQL vs Events)
- API maturity levels (Level 0 → Level 3 HATEOAS)
- BIAN service domain alignment

---

### [2. API Design Principles](./02-api-design-principles.md)
**Comprehensive guide for REST, GraphQL, and gRPC APIs**

#### Part 1: Universal Principles
- API-first thinking and consumer-centric design
- Consistency, evolvability, security, and observability
- Protocol selection framework

#### Part 2: REST API Design
- Resource modelling and URI conventions
- HTTP methods, idempotency, and bulk operations
- **Response envelopes:** When to wrap data (with video guide)
- **Complete HTTP examples:** GET, POST, PUT, PATCH, DELETE with headers
- **Idempotency keys:** Safe retry patterns for POST operations
- JSON standards, pagination, filtering
- **HTTP caching:** Cache-Control, ETag, conditional requests
- Error handling (RFC 7807) with comprehensive templates
- Versioning strategies

#### Part 3: GraphQL API Design
- Schema-first development and naming conventions
- Queries, mutations, and subscriptions
- Relay pagination and error handling
- Performance (query complexity, N+1 prevention)

#### Part 4: gRPC API Design
- Protocol Buffers and service design
- Message design, field numbers, well-known types
- Error handling and status codes
- Streaming patterns (unary, server, client, bidirectional)

#### Part 5: Cross-Cutting Concerns
- **Authentication and authorisation:**
  - OAuth 2.0, JWT, Bearer tokens
  - API Keys and mTLS
  - 401 vs 403 status codes
  - Token storage and rotation best practices
- **Security best practices:**
  - CORS configuration and security warnings
  - Rate limiting with X-RateLimit headers
  - Input validation and SQL injection prevention
  - Security headers (HSTS, CSP, X-Frame-Options)
  - Security logging and anomaly detection
- Documentation requirements
- Observability (logging, metrics, tracing)
- API lifecycle and ownership

---

### [3. API Development Practices](./03-api-development-practices.md)
**Build, test, and deliver APIs using proven patterns**

#### Development Environment
- **Three Musketeers Pattern:** Docker + Docker Compose + Make
- Standard Makefile targets (init, run, test, build, etc.)
- Local dependency management with WireMock

#### Testing Strategy
- **BDD (Behaviour-Driven Development):** Gherkin specs for API behaviour
- Unit, component, integration, and E2E tests
- Consumer-driven contract testing with Pact
- Test data management

#### CI/CD Pipeline
- Pipeline stages: lint → build → test → security scan → deploy
- Quality gates (80% coverage, zero critical vulnerabilities)
- Branch strategy and deployment patterns (blue/green, canary)

#### Observability
- Structured JSON logging with required fields
- RED metrics (Rate, Errors, Duration)
- Distributed tracing with W3C Trace Context
- Health check endpoints

---

### [4. Tooling Matrix](./04-tooling-matrix.md)
**Language and framework selection guide**

Quick reference for:
- Approved languages and frameworks by use case
- Testing, mocking, and contract testing tools
- Linting, formatting, and code generation tools
- Cross-language standards (OpenAPI, Spectral, WireMock, Docker)

**Language Quick Guide:**
- **Next.js:** BFF pattern, React frontends, rapid prototyping
- **Python:** Data-intensive APIs, ML integration
- **Go:** High-performance, infrastructure services
- **C#/.NET:** Enterprise integration, existing .NET ecosystems

---

## Language-Specific Guides

Detailed implementation guidance for each supported language stack:

| Guide | Framework | Use Cases |
|-------|-----------|-----------|
| [Next.js / TypeScript](./language-guides/nextjs-practices.md) | Next.js API Routes | BFF, lightweight APIs, rapid iteration |
| [Python](./language-guides/python-practices.md) | FastAPI | Data processing, ML integration |
| [Go](./language-guides/go-practices.md) | Chi / Standard Library | High-performance, low-latency services |
| [C# / .NET](./language-guides/csharp-practices.md) | ASP.NET Core | Enterprise integration, .NET ecosystems |

Each guide covers:
- Framework setup and project structure
- Dependency management and configuration
- Testing patterns and tooling
- Deployment and containerization
- Code examples and best practices

---

## Document Relationships

```mermaid
graph TD
    A[Strategy & Governance<br/>BIAN alignment, architectural decisions]
    B[API Design Principles<br/>What to build]
    C[Development Practices<br/>How to build]
    D[Tooling Matrix<br/>Tools to use]
    E[Language-Specific Guides<br/>Next.js Implementation]
    F[Language-Specific Guides<br/>Python Implementation]
    G[Language-Specific Guides<br/>Go Implementation]
    H[Language-Specific Guides<br/>C# Implementation]

    A --> B
    A --> C
    B <--> C
    B --> D
    C --> D
    D --> E
    D --> F
    D --> G
    D --> H

    style A fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style B fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style C fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style D fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style E fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style F fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style G fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style H fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
```

---

## Key Principles Summary

### Design Principles
✅ **API-First:** Contract before code (OpenAPI/Protobuf)
✅ **Consumer-Centric:** Design from consumer perspective
✅ **Consistent:** Predictable patterns across all APIs
✅ **Evolvable:** Non-breaking changes, additive evolution
✅ **Secure:** Authentication, authorisation, data protection
✅ **Observable:** Logging, metrics, distributed tracing

### Development Practices
✅ **Three Musketeers:** Docker + Docker Compose + Make
✅ **Contract-First:** OpenAPI as source of truth
✅ **Test Pyramid:** Unit → Component → BDD → Contract → Integration
✅ **CI/CD:** Automated quality gates and deployment
✅ **Structured Logging:** JSON with required fields
✅ **Health Checks:** Liveness and readiness probes

### BIAN Alignment
✅ **Service Domains:** Map capabilities to BIAN landscape
✅ **Control Records:** Asset-first API design
✅ **Action Terms:** Execute, Evaluate, Update, Request, Retrieve
✅ **Behaviour Qualifiers:** As path segments
✅ **Semantic Validation:** Contract validation against BIAN

---

## Getting Help

### Questions About Standards
- **API Design:** See [API Design Principles](./02-api-design-principles.md)
- **Response Envelopes:** See [Section 7.1.1](./02-api-design-principles.md#711-response-envelopes-when-to-wrap-your-data) + [Video Guide](./resources/API_Envelopes__More_Than_Just_Data.mp4)
- **HTTP Caching:** See [Section 7.6](./02-api-design-principles.md#76-http-caching-and-conditional-requests)
- **Idempotency Keys:** See [Section 6.5](./02-api-design-principles.md#65-idempotency-keys-making-post-operations-safe-to-retry)
- **Authentication & Security:** See [Section 22](./02-api-design-principles.md#22-security)
- **BIAN Alignment:** See [Strategy & Governance](./01-strategy-and-governance.md)
- **Testing:** See [Development Practices](./03-api-development-practices.md#4-testing-strategy)
- **Tooling:** See [Tooling Matrix](./04-tooling-matrix.md)

### Implementation Support
- **Language Questions:** Check your [language guide](./language-guides/)
- **Contract Testing:** See Pact section in [Development Practices](./03-api-development-practices.md#46-consumer-driven-contract-tests)
- **CI/CD Setup:** See [Pipeline Stages](./03-api-development-practices.md#51-pipeline-stages)

### Exceptions and Deviations
All deviations from these standards must be:
1. Documented with clear rationale
2. Reviewed by the architecture team
3. Time-boxed with a remediation plan (if temporary)

---

## Resources

Supplementary materials supporting the documentation:

- **[Video Resources](./resources/):** Educational videos including "API Envelopes: More Than Just Data"
- **[Diagrams and Images](./resources/):** Architecture diagrams and visual references
- See the [resources README](./resources/README.md) for a complete catalogue

---

## Archive

Historical versions of documents are stored in the [`archive/`](./archive/) folder for reference. These should not be used for new development.

---

## Document History

| Version | Date | Changes |
|---------|------|---------|
| 2.0 | 2026-01-28 | Reorganised to hybrid BIAN + general practices structure |
| 1.0 | [Previous Date] | Initial BIAN-aligned structure |

---

## Feedback and Contributions

To suggest improvements to these standards:
1. Raise an issue or PR in this repository
2. Discuss with the API Standards working group
3. Present at architecture review forum

**Document Owners:** [Team Name]
**Contact:** [Team Contact Info]
