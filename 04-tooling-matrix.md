# API Tooling Matrix

**Last Updated:** 2026-01-28
**Version:** 2.0

---

## Overview

This document provides a quick reference for approved tooling across each language stack. For detailed guidance, refer to the language-specific practices documents.

---

## Example Tooling by Language

| Concern | Next.js / TypeScript | Python | Go | C# / .NET |
|---------|---------------------|--------|-----|-----------|
| **Framework** | Next.js API Routes | FastAPI | Chi | ASP.NET Core |
| **Runtime** | Node.js 20+ | Python 3.11+ | Go 1.22+ | .NET 8 |
| **Package Manager** | npm | pip / Poetry | go mod | NuGet |
| **Validation** | Zod | Pydantic | Custom | FluentValidation |
| **ORM / Data Access** | Prisma / Drizzle | SQLAlchemy | sqlc / GORM | EF Core |
| **Unit Testing** | Jest | pytest | go test | xUnit |
| **BDD Framework** | Cucumber.js | Behave | Godog | SpecFlow |
| **Contract Testing** | Pact JS | Pact Python | Pact Go | PactNet |
| **Mocking** | Jest mocks / MSW | pytest-mock | mockery / gomock | Moq / NSubstitute |
| **Linting** | ESLint | Ruff | golangci-lint | Roslyn Analyzers |
| **Formatting** | Prettier | Ruff | gofmt / goimports | dotnet format |
| **Type Checking** | TypeScript | mypy | (native) | (native) |
| **OpenAPI Codegen** | openapi-typescript | datamodel-codegen | oapi-codegen | NSwag |
| **Hot Reload** | Next.js (built-in) | uvicorn --reload | Air | dotnet watch |
| **HTTP Client** | fetch / axios | httpx | net/http | HttpClient |

---

## Cross-Language Tooling

These tools are used regardless of language choice:

| Concern | Tool |
|---------|------|
| **API Specification** | OpenAPI 3.0+ |
| **Spec Linting** | Spectral |
| **Spec Documentation** | Redocly |
| **External Mocking** | WireMock |
| **Containerisation** | Docker |
| **Local Orchestration** | Docker Compose |
| **Build Interface** | Make |
| **Container Registry** | Docker Hub / AWS ECR / Azure ACR / GCP Artifact Registry |
| **CI/CD** | GitHub Actions |
| **Orchestration** | Kubernetes |

---

## Standard Makefile Targets

All projects must implement these targets (implementation varies by language):

| Target | Purpose |
|--------|---------|
| `make init` | First-time setup |
| `make deps` | Install dependencies |
| `make run` | Start application |
| `make run-deps` | Start dependencies only |
| `make stop` | Stop containers |
| `make clean` | Remove artifacts |
| `make lint` | Run linters |
| `make fmt` | Format code |
| `make fmt-check` | Check formatting |
| `make test` | Unit tests |
| `make test-bdd` | BDD / behaviour tests |
| `make test-contract` | Contract tests |
| `make test-int` | Integration tests |
| `make test-all` | All tests |
| `make build` | Build application |
| `make docker-build` | Build Docker image |
| `make spec-lint` | Lint OpenAPI spec |
| `make spec-gen` | Generate code from spec |
| `make spec-docs` | Generate API docs |

---

## Testing Strategy by Type

| Test Type | Scope | Speed | Tools |
|-----------|-------|-------|-------|
| **Unit** | Single function/method | Fast (ms) | Language test framework + mocks |
| **Component** | Single service + DB | Medium (s) | Docker Compose + test framework |
| **BDD** | API behaviour | Medium (s) | Cucumber/Behave/Godog/SpecFlow |
| **Contract** | Consumer-provider | Medium (s) | Pact |
| **Integration** | Multiple services | Slow (min) | Docker Compose + test framework |
| **E2E** | Full user journey | Slowest | Playwright / Cypress (if UI) |

---

## Quick Decision Guide

Use this flowchart to select the most appropriate language and framework for your API:

```mermaid
flowchart TD
    Start([Select Language<br/>for API]) --> Q1{High throughput /<br/>low latency<br/>required?}

    Q1 -->|YES| Go[Go + Chi<br/>• High performance<br/>• Minimal footprint<br/>• Infrastructure services]
    Q1 -->|NO| Q2{Data processing /<br/>ML integration<br/>needed?}

    Q2 -->|YES| Python[Python + FastAPI<br/>• pandas, numpy<br/>• ML models<br/>• Data-intensive APIs]
    Q2 -->|NO| Q3{Existing .NET<br/>ecosystem?}

    Q3 -->|YES| CSharp[C# + ASP.NET Core<br/>• Enterprise patterns<br/>• .NET integration<br/>• Legacy system support]
    Q3 -->|NO| Q4{Building BFF for<br/>React/Next.js<br/>frontend?}

    Q4 -->|YES| NextJS[Next.js + TypeScript<br/>• Backend for Frontend<br/>• Rapid prototyping<br/>• Full-stack TypeScript]
    Q4 -->|NO| Default{Team's strongest<br/>language?}

    Default -->|TypeScript| NextJS
    Default -->|Python| Python
    Default -->|Go| Go
    Default -->|C#| CSharp

    style Start fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Go fill:#b2dfdb,stroke:#00695c,stroke-width:3px
    style Python fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style CSharp fill:#e1bee7,stroke:#6a1b9a,stroke-width:3px
    style NextJS fill:#bbdefb,stroke:#1976d2,stroke-width:3px
    style Q1 fill:#e1f5fe,stroke:#0277bd
    style Q2 fill:#e1f5fe,stroke:#0277bd
    style Q3 fill:#e1f5fe,stroke:#0277bd
    style Q4 fill:#e1f5fe,stroke:#0277bd
    style Default fill:#f5f5f5,stroke:#616161
```

### Selection Criteria Summary

**Next.js + TypeScript:**
- Building a BFF for a React/Next.js frontend
- Need quick iteration and prototyping
- Team is strongest in TypeScript
- Full-stack JavaScript/TypeScript environment

**Python + FastAPI:**
- API involves data processing (pandas, numpy)
- Integrating ML models
- Team is strongest in Python
- Data science/analytics workloads

**Go + Chi:**
- High throughput / low latency required
- Building infrastructure or platform services
- Minimal container footprint needed
- Team is strongest in Go

**C# + ASP.NET Core:**
- Integrating with existing .NET ecosystem
- Enterprise patterns required
- Team is strongest in C#
- Windows-centric infrastructure

---

## Related Documents

| Document | Purpose |
|----------|---------|
| [Strategy & Governance](./01-strategy-and-governance.md) | BIAN alignment and architectural decisions |
| [API Design Principles](./02-api-design-principles.md) | What a well-designed API looks like |
| [API Development Practices](./03-api-development-practices.md) | Language-agnostic development practices |
| [Next.js API Practices](./language-guides/nextjs-practices.md) | Next.js/TypeScript specifics |
| [Python API Practices](./language-guides/python-practices.md) | Python/FastAPI specifics |
| [Go API Practices](./language-guides/go-practices.md) | Go specifics |
| [C# API Practices](./language-guides/csharp-practices.md) | C#/.NET specifics |

---

## Document History

| Version | Date | Changes |
|---------|------|---------|
| 2.0 | 2026-01-28 | Updated links to new file structure, removed organisation-specific references |
| 1.0 | [Previous Date] | Initial release |
