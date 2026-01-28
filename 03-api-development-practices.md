# API Development Practices & Tooling

**Document Owner:** [Team Name]  
**Last Updated:** [Date]  
**Version:** 1.0

---

## 1. Introduction

### 1.1 Purpose

This document defines how we build, test, and deliver APIs. It establishes language-agnostic practices for development environments, testing strategies, CI/CD, and observability.

### 1.2 Related Documents

| Document | Purpose |
|----------|---------|
| **API Design Principles** | Defines *what* a well-designed API looks like |
| **Next.js API Practices** | Language-specific guidance for Next.js/TypeScript APIs |
| **Python API Practices** | Language-specific guidance for Python APIs |
| **Go API Practices** | Language-specific guidance for Go APIs |
| **C# API Practices** | Language-specific guidance for C#/.NET APIs |

### 1.3 Team Expectations

All team members are expected to follow these practices. Language-specific implementations should follow both this document and the relevant language practices document. Deviations should be discussed with the team and documented if approved.

---

## 2. Development Environment

### 2.1 Three Musketeers Pattern

We use the Three Musketeers pattern to ensure consistency across local development, CI, and production environments. The three components are:

| Component | Purpose |
|-----------|---------|
| **Docker** | Containerised runtime - eliminates "works on my machine" issues |
| **Docker Compose** | Local environment orchestration - dependencies, databases, mocks |
| **Make** | Consistent command interface - single entry point for all operations |

### 2.2 Why Three Musketeers?

- **Reproducibility:** Every developer runs the same environment
- **CI/CD Parity:** Local commands are identical to pipeline commands
- **Onboarding:** New team members can be productive in minutes, not days
- **No Local Dependencies:** No need to install language runtimes, databases, or tools locally (except Docker and Make)

### 2.3 Standard Makefile Targets

Every API project must include a Makefile with these standard targets. The implementation of each target will vary by language (see language-specific practices documents), but the interface must be consistent:

```makefile
# Setup and dependencies
make init          # First-time setup (pull images, create volumes, etc.)
make deps          # Install/update dependencies

# Development
make run           # Start the application locally
make run-deps      # Start dependencies only (database, mocks, etc.)
make stop          # Stop all running containers
make clean         # Remove all containers, volumes, and generated files

# Code quality
make lint          # Run linters
make fmt           # Format code
make fmt-check     # Check formatting without modifying

# Testing
make test          # Run unit tests
make test-int      # Run integration tests
make test-contract # Run contract tests
make test-bdd      # Run BDD/behaviour tests
make test-all      # Run all tests

# Build and release
make build         # Build the application
make docker-build  # Build Docker image
make publish       # Publish artifacts (CI only)

# API Specification
make spec-lint     # Lint OpenAPI specification
make spec-gen      # Generate code from specification
make spec-docs     # Generate documentation from specification
```

**Why consistent targets matter:**
- CI/CD pipelines use the same commands regardless of language
- Developers can switch between projects without learning new commands
- Onboarding is faster when the interface is predictable

### 2.4 Docker Compose Structure

Organise Docker Compose files for different use cases:

```
docker/
├── docker-compose.yml          # Base configuration
├── docker-compose.dev.yml      # Local development overrides
├── docker-compose.test.yml     # Test environment configuration
└── docker-compose.ci.yml       # CI-specific configuration
```

**Example base configuration:**

```yaml
version: '3.8'

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - DATABASE_URL=postgres://app:app@db:5432/appdb
    depends_on:
      - db
      - wiremock

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=app
      - POSTGRES_PASSWORD=app
      - POSTGRES_DB=appdb
    volumes:
      - postgres_data:/var/lib/postgresql/data

  wiremock:
    image: wiremock/wiremock:latest
    ports:
      - "8081:8080"
    volumes:
      - ./mocks:/home/wiremock

volumes:
  postgres_data:
```

### 2.5 Local Dependencies and Mocking

Use WireMock or similar for mocking external dependencies:

- Mock external APIs that are not owned by your team
- Use realistic test data that represents production scenarios
- Version control your mock configurations
- Keep mocks in sync with actual API contracts

---

## 3. Contract-First Development

### 3.1 OpenAPI as Source of Truth

The OpenAPI specification is the contract. Development follows this flow:

```
1. Design API contract (OpenAPI spec)
        ↓
2. Review and approve contract
        ↓
3. Generate server stubs and client SDKs
        ↓
4. Implement business logic
        ↓
5. Validate implementation against contract
```

### 3.2 Specification Structure

Organise OpenAPI specifications for maintainability:

```
api/
├── openapi.yaml              # Main specification file
├── paths/                    # Path definitions (split by resource)
│   ├── accounts.yaml
│   └── transactions.yaml
├── schemas/                  # Reusable schema definitions
│   ├── Account.yaml
│   ├── Transaction.yaml
│   └── Error.yaml
└── examples/                 # Request/response examples
    ├── account-response.json
    └── error-response.json
```

### 3.3 Specification Review Process

1. Create spec in a feature branch
2. Run `make spec-lint` to validate
3. Generate documentation for review
4. Raise PR for team review
5. Consumer teams review breaking changes
6. Merge triggers code generation

### 3.4 Code Generation

Use code generation to ensure implementation matches specification:

- Generate server stubs/interfaces from spec
- Generate request/response models
- Generate client SDKs for consumers
- Regenerate on every spec change

Approved tools: [specify your organisation's approved generators]

---

## 4. Testing Strategy

### 4.1 Test Pyramid

Our testing strategy follows the test pyramid, with emphasis on fast, reliable tests at lower levels:

```mermaid
flowchart BT
    Unit[Unit Tests<br/>Many • Fast • Isolated]
    Component[Component Tests<br/>Service + DB]
    Integration[Integration Tests<br/>Real dependencies]
    Contract[Contract Tests<br/>Consumer-Provider]
    E2E[E2E Tests<br/>Few • Slow • End-to-end]

    Unit --> Component
    Component --> Integration
    Integration --> Contract
    Contract --> E2E

    style Unit fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
    style Component fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style Integration fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style Contract fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
    style E2E fill:#ffccbc,stroke:#d84315,stroke-width:2px
```

### 4.2 Behaviour-Driven Development (BDD)

Use BDD to define API behaviour in collaboration with stakeholders. Specifications should be written in Gherkin format and automated.

**Example feature specification:**

```gherkin
Feature: Account Balance Retrieval

  As an account holder
  I want to retrieve my account balance
  So that I can understand my financial position

  Scenario: Successfully retrieve account balance
    Given I am authenticated as customer "cust-123"
    And I have an account "acc-456" with balance of 1500.00 AUD
    When I request the account details for "acc-456"
    Then the response status should be 200
    And the response should contain:
      | field              | value   |
      | id                 | acc-456 |
      | balance.amount     | 1500.00 |
      | balance.currency   | AUD     |

  Scenario: Account not found
    Given I am authenticated as customer "cust-123"
    When I request the account details for "acc-nonexistent"
    Then the response status should be 404
    And the error type should be "https://api.example.com/problems/not-found"

  Scenario: Unauthorised access to another customer's account
    Given I am authenticated as customer "cust-123"
    And account "acc-789" belongs to customer "cust-other"
    When I request the account details for "acc-789"
    Then the response status should be 403
```

### 4.3 Unit Tests

- Test individual functions and methods in isolation
- Mock external dependencies
- Aim for high coverage of business logic
- Fast execution (milliseconds)

### 4.4 Component Tests

- Test a single service with mocked external dependencies
- Use Docker Compose to spin up the service and its database
- Test API endpoints through HTTP
- Validate request/response handling, validation, error handling

### 4.5 Integration Tests

- Test interactions with real external dependencies
- Use test instances of databases, message queues, etc.
- Run in CI environment with appropriate infrastructure
- Slower but higher confidence

### 4.6 Consumer-Driven Contract Tests

Use contract testing to verify API compatibility with consumers:

**Provider side:**
- Verify that the API satisfies all consumer contracts
- Run contract tests in CI before deployment
- Prevent breaking changes from reaching production

**Consumer side:**
- Define expectations as contracts
- Publish contracts to a shared broker
- Test against provider contracts in CI

Recommended tool: Pact

**Example Pact interaction:**

```json
{
  "description": "a request for an account",
  "providerState": "account acc-456 exists",
  "request": {
    "method": "GET",
    "path": "/v1/accounts/acc-456"
  },
  "response": {
    "status": 200,
    "headers": {
      "Content-Type": "application/json"
    },
    "body": {
      "id": "acc-456",
      "accountName": "Everyday Access",
      "balance": {
        "amount": 1500.00,
        "currency": "AUD"
      }
    },
    "matchingRules": {
      "$.body.balance.amount": { "match": "type" }
    }
  }
}
```

### 4.7 End-to-End Tests

- Test complete user journeys across multiple services
- Keep to a minimum - expensive to maintain
- Run in dedicated test environment
- Focus on critical business flows only

### 4.8 Test Data Management

- Use factories/builders to create test data
- Never use production data in tests
- Reset state between test runs
- Use realistic but synthetic data
- Version control test data fixtures

---

## 5. CI/CD Pipeline

### 5.1 Pipeline Stages

Every API project should have a pipeline with these stages:

```mermaid
flowchart TD
    Commit([Commit]) --> Lint

    Lint[1. Lint & Format Check<br/>• Code linting<br/>• OpenAPI spec linting<br/>• Formatting check]
    Lint --> Build

    Build[2. Build<br/>• Compile/build application<br/>• Generate code from spec<br/>• Build Docker image]
    Build --> Unit

    Unit[3. Unit Tests<br/>• Run unit tests<br/>• Generate coverage report<br/>• Fail if coverage below threshold]
    Unit --> Component

    Component[4. Component Tests<br/>• Spin up service with dependencies<br/>• Run BDD specs against API<br/>• Run contract provider verification]
    Component --> Security

    Security[5. Security Scan<br/>• Dependency vulnerability scan<br/>• Container image scan<br/>• SAST]
    Security --> Publish

    Publish[6. Publish<br/>• Push Docker image to registry<br/>• Publish OpenAPI spec to catalogue<br/>• Tag release]
    Publish --> Test

    Test[7. Deploy to Test<br/>• Deploy to test environment<br/>• Run smoke tests<br/>• Run integration tests]
    Test --> Approval

    Approval{Manual<br/>Approval}
    Approval -->|Approved| Prod
    Approval -->|Rejected| End1([Stop])

    Prod[8. Deploy to Production<br/>• Blue/green or canary deployment<br/>• Post-deployment verification]
    Prod --> End2([Complete])

    style Commit fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Lint fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style Build fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style Unit fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style Component fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style Security fill:#ffebee,stroke:#c62828,stroke-width:2px
    style Publish fill:#e0f2f1,stroke:#00695c,stroke-width:2px
    style Test fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style Approval fill:#e1f5fe,stroke:#0277bd,stroke-width:2px
    style Prod fill:#c8e6c9,stroke:#1b5e20,stroke-width:3px
    style End1 fill:#ffcdd2,stroke:#b71c1c,stroke-width:2px
    style End2 fill:#c8e6c9,stroke:#1b5e20,stroke-width:2px
```

### 5.2 Quality Gates

Pipelines must enforce these quality gates:

| Gate | Threshold |
|------|-----------|
| Unit test coverage | Minimum 80% |
| All tests passing | 100% |
| No critical/high vulnerabilities | 0 |
| OpenAPI spec valid | Required |
| Contract tests passing | 100% |

### 5.3 Branch Strategy

- `main` - production-ready code, protected
- `feature/*` - feature development branches
- `fix/*` - bug fix branches
- `release/*` - release preparation (if needed)

All changes to `main` require:
- Passing CI pipeline
- Code review approval
- No merge conflicts

### 5.4 Deployment Patterns

**Blue/Green Deployment:**
- Maintain two identical production environments
- Deploy to inactive environment
- Switch traffic after verification
- Instant rollback capability

**Canary Deployment:**
- Deploy to small subset of instances
- Monitor for errors and performance
- Gradually increase traffic
- Rollback if issues detected

---

## 6. Observability

### 6.1 Logging Standards

Structured JSON logging with consistent fields:

```json
{
  "timestamp": "2024-03-15T14:30:00.123Z",
  "level": "INFO",
  "message": "Request processed",
  "service": "accounts-api",
  "traceId": "abc123def456",
  "spanId": "span789",
  "requestId": "req-001",
  "method": "GET",
  "path": "/v1/accounts/acc-456",
  "statusCode": 200,
  "durationMs": 45,
  "customerId": "cust-123"
}
```

**Required fields for all log entries:**
- `timestamp` - ISO 8601 format
- `level` - DEBUG, INFO, WARN, ERROR
- `message` - Human-readable description
- `service` - Service name
- `traceId` - Distributed trace ID

**Required fields for request logs:**
- `requestId` - Unique request identifier
- `method` - HTTP method
- `path` - Request path (without sensitive data)
- `statusCode` - Response status code
- `durationMs` - Request duration

**Sensitive data handling:**
- Never log authentication tokens
- Mask PII (card numbers, account numbers in some contexts)
- Use field-level redaction

### 6.2 Metrics

Expose standard metrics for all APIs:

**RED metrics (Rate, Errors, Duration):**
- `http_requests_total` - Counter of requests by method, path, status
- `http_request_duration_seconds` - Histogram of request latency
- `http_requests_in_flight` - Gauge of current active requests

**Business metrics:**
- Define custom metrics for key business operations
- Use consistent naming conventions
- Include relevant labels/dimensions

### 6.3 Distributed Tracing

- Propagate trace context across service boundaries
- Use W3C Trace Context standard headers
- Instrument key operations as spans
- Include relevant attributes on spans

### 6.4 Health Check Endpoints

Every API must expose health check endpoints:

**Liveness probe:** `/health/live`
- Returns 200 if the process is running
- Used by orchestrator to restart unhealthy instances

**Readiness probe:** `/health/ready`
- Returns 200 if the service can accept traffic
- Checks dependencies (database, downstream services)
- Used by load balancer to route traffic

**Response format:**
```json
{
  "status": "UP",
  "checks": {
    "database": { "status": "UP" },
    "redis": { "status": "UP" },
    "downstream-service": { "status": "UP", "latencyMs": 12 }
  }
}
```

---

## 7. Tooling Standards

### 7.1 Approved Languages and Frameworks

| Language | Primary Framework | Use Case |
|----------|------------------|----------|
| **Next.js / TypeScript** | Next.js API Routes | BFF (Backend-for-Frontend), lightweight APIs |
| **Python** | FastAPI | Data-intensive APIs, ML integration |
| **Go** | Standard library / Chi | High-performance, infrastructure APIs |
| **C# / .NET** | ASP.NET Core | Enterprise integration, existing .NET ecosystems |

See the language-specific practices documents for detailed framework guidance.

### 7.2 Cross-Language Tooling

| Purpose | Tool |
|---------|------|
| API Specification | OpenAPI 3.0+ |
| Spec Linting | Spectral |
| Contract Testing | Pact |
| Mocking | WireMock |
| Container Runtime | Docker |
| Orchestration | Kubernetes |

### 7.3 Linting and Formatting

**Code:**
- Use language-standard linters and formatters (see language-specific docs)
- Configure in project, not individual IDEs
- Enforce in CI pipeline
- Pre-commit hooks recommended

**OpenAPI:**
- Spectral for OpenAPI linting
- Custom rulesets for organisation standards

### 7.4 IDE Setup

While developers may use their preferred IDE, ensure:

- EditorConfig file for basic formatting consistency
- Shared run configurations where possible
- Docker and Make integration

---

## 8. Project Structure

### 8.1 Common Repository Elements

Regardless of language, every API repository must include:

```
my-api/
├── .github/                  # GitHub Actions workflows
│   └── workflows/
│       └── ci.yml
├── api/                      # OpenAPI specifications
│   ├── openapi.yaml
│   ├── paths/
│   └── schemas/
├── docker/                   # Docker configurations
│   ├── Dockerfile
│   └── docker-compose.yml
├── mocks/                    # WireMock configurations
├── test/                     # Test specifications
│   ├── features/             # BDD feature files (Gherkin)
│   ├── contracts/            # Pact contracts
│   └── fixtures/             # Test data
├── scripts/                  # Utility scripts
├── Makefile                  # Make targets (standard interface)
├── README.md                 # Project documentation
└── .editorconfig             # Editor configuration
```

Language-specific directory structures (e.g., `src/`, `cmd/`, `internal/`) are defined in the language-specific practices documents.

### 8.2 README Requirements

Every repository must have a README.md containing:

1. Project description and purpose
2. Prerequisites (Docker, Make)
3. Quick start instructions (`make init && make run`)
4. Available Make targets
5. API documentation link
6. Team contact information

---

## Appendix A: Generic Docker Compose Template

This template shows the common structure. Language-specific service configurations are in the language-specific documents.

```yaml
version: '3.8'

services:
  api:
    build:
      context: .
      dockerfile: docker/Dockerfile
    ports:
      - "8080:8080"
    environment:
      - DATABASE_URL=postgres://app:app@db:5432/appdb?sslmode=disable
      - DOWNSTREAM_API_URL=http://wiremock:8080
      - LOG_LEVEL=debug
    depends_on:
      db:
        condition: service_healthy
      wiremock:
        condition: service_started

  db:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=app
      - POSTGRES_PASSWORD=app
      - POSTGRES_DB=appdb
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./scripts/init-db.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 5s
      timeout: 5s
      retries: 5

  wiremock:
    image: wiremock/wiremock:latest
    ports:
      - "8081:8080"
    volumes:
      - ./mocks:/home/wiremock
    command: --verbose --global-response-templating

volumes:
  postgres_data:
```

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | YYYY-MM-DD | [Author] | Initial release |
