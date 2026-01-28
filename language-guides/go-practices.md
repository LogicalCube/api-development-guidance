# Go API Practices

**Document Owner:** [Team Name]  
**Last Updated:** [Date]  
**Version:** 1.0

---

## 1. Overview

### 1.1 Purpose

This document provides Go-specific guidance for building APIs. It supplements the language-agnostic **API Development Practices & Tooling** document.

### 1.2 When to Use Go for APIs

Go is appropriate for:

- High-throughput, low-latency APIs
- Infrastructure and platform services
- APIs with significant concurrency requirements
- Microservices requiring small container footprints

---

## 2. Framework & Architecture

### 2.1 Framework Choice

| Option | Use Case |
|--------|----------|
| **Standard library (net/http)** | Simple APIs, maximum control |
| **Chi** | RESTful APIs, middleware-centric (preferred) |
| **Gin** | High-performance, familiar Express-like API |
| **Echo** | Similar to Gin with slightly different ergonomics |

Chi is preferred for most use cases due to its composable middleware and idiomatic Go design.

### 2.2 Chi Router Example

```go
// cmd/server/main.go
package main

import (
    "log"
    "net/http"
    
    "github.com/go-chi/chi/v5"
    "github.com/go-chi/chi/v5/middleware"
    
    "myapi/internal/handler"
    "myapi/internal/repository"
    "myapi/internal/service"
    mw "myapi/internal/middleware"
)

func main() {
    // Dependencies
    repo := repository.NewAccountRepository(db)
    svc := service.NewAccountService(repo)
    h := handler.NewAccountHandler(svc)
    
    // Router
    r := chi.NewRouter()
    
    // Middleware
    r.Use(middleware.RequestID)
    r.Use(middleware.RealIP)
    r.Use(mw.Logger)
    r.Use(mw.Recoverer)
    
    // Routes
    r.Route("/api/v1", func(r chi.Router) {
        r.Use(mw.Authenticate)
        
        r.Route("/accounts", func(r chi.Router) {
            r.Get("/", h.ListAccounts)
            r.Post("/", h.CreateAccount)
            r.Route("/{accountID}", func(r chi.Router) {
                r.Get("/", h.GetAccount)
                r.Put("/", h.UpdateAccount)
                r.Delete("/", h.DeleteAccount)
            })
        })
    })
    
    log.Println("Starting server on :8080")
    log.Fatal(http.ListenAndServe(":8080", r))
}
```

### 2.3 Handler Implementation

```go
// internal/handler/account.go
package handler

import (
    "encoding/json"
    "net/http"
    
    "github.com/go-chi/chi/v5"
    
    "myapi/internal/model"
    "myapi/internal/service"
    "myapi/internal/apierror"
)

type AccountHandler struct {
    service *service.AccountService
}

func NewAccountHandler(s *service.AccountService) *AccountHandler {
    return &AccountHandler{service: s}
}

func (h *AccountHandler) GetAccount(w http.ResponseWriter, r *http.Request) {
    accountID := chi.URLParam(r, "accountID")
    
    account, err := h.service.GetAccount(r.Context(), accountID)
    if err != nil {
        apierror.WriteError(w, err)
        return
    }
    
    if account == nil {
        apierror.WriteNotFound(w, "Account", accountID)
        return
    }
    
    writeJSON(w, http.StatusOK, account)
}

func (h *AccountHandler) CreateAccount(w http.ResponseWriter, r *http.Request) {
    var req model.CreateAccountRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        apierror.WriteBadRequest(w, "Invalid request body")
        return
    }
    
    if err := req.Validate(); err != nil {
        apierror.WriteValidationError(w, err)
        return
    }
    
    account, err := h.service.CreateAccount(r.Context(), req)
    if err != nil {
        apierror.WriteError(w, err)
        return
    }
    
    writeJSON(w, http.StatusCreated, account)
}

func writeJSON(w http.ResponseWriter, status int, data any) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(data)
}
```

### 2.4 Domain Models

```go
// internal/model/account.go
package model

import (
    "errors"
    "time"
    
    "github.com/shopspring/decimal"
)

type AccountType string

const (
    AccountTypeEveryday    AccountType = "EVERYDAY"
    AccountTypeSavings     AccountType = "SAVINGS"
    AccountTypeTermDeposit AccountType = "TERM_DEPOSIT"
)

type Currency string

const (
    CurrencyAUD Currency = "AUD"
    CurrencyUSD Currency = "USD"
    CurrencyNZD Currency = "NZD"
)

type Balance struct {
    Amount   decimal.Decimal `json:"amount"`
    Currency Currency        `json:"currency"`
}

type Account struct {
    ID          string      `json:"id"`
    AccountName string      `json:"accountName"`
    AccountType AccountType `json:"accountType"`
    Balance     Balance     `json:"balance"`
    CreatedAt   time.Time   `json:"createdAt"`
}

type CreateAccountRequest struct {
    AccountName    string          `json:"accountName"`
    AccountType    AccountType     `json:"accountType"`
    InitialDeposit decimal.Decimal `json:"initialDeposit,omitempty"`
}

func (r CreateAccountRequest) Validate() error {
    var errs []ValidationError
    
    if r.AccountName == "" {
        errs = append(errs, ValidationError{
            Field:   "accountName",
            Code:    "REQUIRED",
            Message: "Account name is required",
        })
    }
    
    if len(r.AccountName) > 100 {
        errs = append(errs, ValidationError{
            Field:   "accountName",
            Code:    "MAX_LENGTH",
            Message: "Account name must not exceed 100 characters",
        })
    }
    
    if r.InitialDeposit.IsNegative() {
        errs = append(errs, ValidationError{
            Field:   "initialDeposit",
            Code:    "INVALID_VALUE",
            Message: "Initial deposit must be positive",
        })
    }
    
    if len(errs) > 0 {
        return &ValidationErrors{Errors: errs}
    }
    
    return nil
}
```

### 2.5 Error Handling (RFC 7807)

```go
// internal/apierror/errors.go
package apierror

import (
    "encoding/json"
    "net/http"
)

type ProblemDetail struct {
    Type     string `json:"type"`
    Title    string `json:"title"`
    Status   int    `json:"status"`
    Detail   string `json:"detail,omitempty"`
    Instance string `json:"instance,omitempty"`
    TraceID  string `json:"traceId,omitempty"`
}

type ValidationProblem struct {
    ProblemDetail
    Errors []ValidationError `json:"errors,omitempty"`
}

type ValidationError struct {
    Field   string `json:"field"`
    Code    string `json:"code"`
    Message string `json:"message"`
}

func WriteNotFound(w http.ResponseWriter, resource, id string) {
    problem := ProblemDetail{
        Type:   "https://api.example.com/problems/not-found",
        Title:  "Not Found",
        Status: http.StatusNotFound,
        Detail: resource + " " + id + " not found",
    }
    writeProblem(w, problem)
}

func WriteBadRequest(w http.ResponseWriter, detail string) {
    problem := ProblemDetail{
        Type:   "https://api.example.com/problems/bad-request",
        Title:  "Bad Request",
        Status: http.StatusBadRequest,
        Detail: detail,
    }
    writeProblem(w, problem)
}

func writeProblem(w http.ResponseWriter, problem ProblemDetail) {
    w.Header().Set("Content-Type", "application/problem+json")
    w.WriteHeader(problem.Status)
    json.NewEncoder(w).Encode(problem)
}
```

---

## 3. Project Structure

```
my-go-api/
├── .github/
│   └── workflows/
│       └── ci.yml
├── api/                        # OpenAPI specifications
│   └── openapi.yaml
├── cmd/
│   └── server/
│       └── main.go             # Application entrypoint
├── internal/
│   ├── handler/                # HTTP handlers
│   │   └── account.go
│   ├── service/                # Business logic
│   │   └── account.go
│   ├── repository/             # Data access
│   │   └── account.go
│   ├── model/                  # Domain models
│   │   └── account.go
│   ├── middleware/             # HTTP middleware
│   │   ├── auth.go
│   │   └── logging.go
│   ├── apierror/               # Error handling
│   │   └── errors.go
│   └── config/                 # Configuration
│       └── config.go
├── pkg/                        # Public packages (if any)
├── test/
│   ├── features/               # BDD feature files
│   ├── contracts/              # Pact contracts
│   ├── integration/            # Integration tests
│   └── fixtures/               # Test data
├── mocks/                      # WireMock stubs
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── Makefile
├── go.mod
├── go.sum
└── README.md
```

---

## 4. Testing

### 4.1 Testing Stack

| Type | Tool |
|------|------|
| Unit Tests | go test (standard library) |
| BDD / Behaviour Tests | godog (Cucumber for Go) |
| Contract Tests | Pact Go |
| Assertions | testify |
| Mocking | mockery, gomock |

### 4.2 BDD with Godog

**Feature file:**
```gherkin
# test/features/accounts.feature
Feature: Account Management

  Scenario: Successfully retrieve account balance
    Given I am authenticated as customer "cust-123"
    And an account "acc-456" exists with balance 1500.00 AUD
    When I request GET "/api/v1/accounts/acc-456"
    Then the response status should be 200
    And the response should contain:
      | field            | value   |
      | id               | acc-456 |
      | balance.amount   | 1500.00 |
      | balance.currency | AUD     |

  Scenario: Account not found
    Given I am authenticated as customer "cust-123"
    When I request GET "/api/v1/accounts/acc-nonexistent"
    Then the response status should be 404
    And the error type should be "https://api.example.com/problems/not-found"
```

**Step definitions:**
```go
// test/features/accounts_test.go
package features

import (
    "context"
    "encoding/json"
    "fmt"
    "net/http"
    "net/http/httptest"
    "strconv"
    "strings"
    
    "github.com/cucumber/godog"
    "github.com/shopspring/decimal"
    
    "myapi/cmd/server"
    "myapi/internal/model"
    "myapi/test/fixtures"
)

type apiContext struct {
    server    *httptest.Server
    authToken string
    response  *http.Response
    body      map[string]any
}

func (ctx *apiContext) iAmAuthenticatedAsCustomer(customerID string) error {
    ctx.authToken = fixtures.GenerateTestToken(customerID)
    return nil
}

func (ctx *apiContext) anAccountExistsWithBalance(accountID string, amount float64, currency string) error {
    fixtures.CreateTestAccount(model.Account{
        ID:          accountID,
        AccountName: "Test Account",
        AccountType: model.AccountTypeEveryday,
        Balance: model.Balance{
            Amount:   decimal.NewFromFloat(amount),
            Currency: model.Currency(currency),
        },
    })
    return nil
}

func (ctx *apiContext) iRequestGET(path string) error {
    req, _ := http.NewRequest(http.MethodGet, ctx.server.URL+path, nil)
    req.Header.Set("Authorization", "Bearer "+ctx.authToken)
    
    client := &http.Client{}
    resp, err := client.Do(req)
    if err != nil {
        return err
    }
    
    ctx.response = resp
    json.NewDecoder(resp.Body).Decode(&ctx.body)
    return nil
}

func (ctx *apiContext) theResponseStatusShouldBe(expected int) error {
    if ctx.response.StatusCode != expected {
        return fmt.Errorf("expected status %d, got %d", expected, ctx.response.StatusCode)
    }
    return nil
}

func (ctx *apiContext) theResponseShouldContain(table *godog.Table) error {
    for _, row := range table.Rows[1:] { // Skip header
        field := row.Cells[0].Value
        expected := row.Cells[1].Value
        
        actual := getNestedValue(ctx.body, field)
        if fmt.Sprintf("%v", actual) != expected {
            return fmt.Errorf("field %s: expected %s, got %v", field, expected, actual)
        }
    }
    return nil
}

func (ctx *apiContext) theErrorTypeShouldBe(expected string) error {
    errorType, ok := ctx.body["type"].(string)
    if !ok || errorType != expected {
        return fmt.Errorf("expected error type %s, got %v", expected, ctx.body["type"])
    }
    return nil
}

func InitializeScenario(ctx *godog.ScenarioContext) {
    api := &apiContext{}
    
    ctx.Before(func(ctx context.Context, sc *godog.Scenario) (context.Context, error) {
        api.server = httptest.NewServer(server.NewRouter())
        fixtures.ClearTestData()
        return ctx, nil
    })
    
    ctx.After(func(ctx context.Context, sc *godog.Scenario, err error) (context.Context, error) {
        api.server.Close()
        return ctx, nil
    })
    
    ctx.Step(`^I am authenticated as customer "([^"]*)"$`, api.iAmAuthenticatedAsCustomer)
    ctx.Step(`^an account "([^"]*)" exists with balance ([\d.]+) (\w+)$`, api.anAccountExistsWithBalance)
    ctx.Step(`^I request GET "([^"]*)"$`, api.iRequestGET)
    ctx.Step(`^the response status should be (\d+)$`, api.theResponseStatusShouldBe)
    ctx.Step(`^the response should contain:$`, api.theResponseShouldContain)
    ctx.Step(`^the error type should be "([^"]*)"$`, api.theErrorTypeShouldBe)
}
```

**Test runner:**
```go
// test/features/main_test.go
package features

import (
    "os"
    "testing"
    
    "github.com/cucumber/godog"
    "github.com/cucumber/godog/colors"
)

var opts = godog.Options{
    Output: colors.Colored(os.Stdout),
    Format: "progress",
    Paths:  []string{"./"},
}

func TestFeatures(t *testing.T) {
    suite := godog.TestSuite{
        ScenarioInitializer: InitializeScenario,
        Options:             &opts,
    }
    
    if suite.Run() != 0 {
        t.Fatal("non-zero status returned, failed to run feature tests")
    }
}
```

### 4.3 Contract Testing with Pact Go

**Provider verification:**
```go
// test/contracts/provider_test.go
package contracts

import (
    "testing"
    
    "github.com/pact-foundation/pact-go/v2/provider"
    
    "myapi/test/fixtures"
)

func TestProvider(t *testing.T) {
    verifier := provider.NewVerifier()
    
    err := verifier.VerifyProvider(t, provider.VerifyRequest{
        Provider:        "AccountsAPI",
        ProviderBaseURL: "http://localhost:8080",
        PactFiles:       []string{"./pacts/WebApp-AccountsAPI.json"},
        StateHandlers: map[string]provider.StateHandlerFunc{
            "account acc-456 exists": func(setup bool, state provider.ProviderStateV3) (provider.ProviderStateV3Response, error) {
                if setup {
                    fixtures.CreateTestAccount(fixtures.DefaultAccount("acc-456"))
                }
                return nil, nil
            },
        },
    })
    
    if err != nil {
        t.Fatal(err)
    }
}
```

### 4.4 Unit Tests

```go
// internal/service/account_test.go
package service_test

import (
    "context"
    "testing"
    
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/mock"
    
    "myapi/internal/model"
    "myapi/internal/service"
    "myapi/internal/repository/mocks"
)

func TestAccountService_GetAccount(t *testing.T) {
    t.Run("returns account when found", func(t *testing.T) {
        mockRepo := mocks.NewAccountRepository(t)
        svc := service.NewAccountService(mockRepo)
        
        expected := &model.Account{ID: "acc-123", AccountName: "Test"}
        mockRepo.On("FindByID", mock.Anything, "acc-123").Return(expected, nil)
        
        result, err := svc.GetAccount(context.Background(), "acc-123")
        
        assert.NoError(t, err)
        assert.Equal(t, expected, result)
        mockRepo.AssertExpectations(t)
    })
    
    t.Run("returns nil when not found", func(t *testing.T) {
        mockRepo := mocks.NewAccountRepository(t)
        svc := service.NewAccountService(mockRepo)
        
        mockRepo.On("FindByID", mock.Anything, "acc-nonexistent").Return(nil, nil)
        
        result, err := svc.GetAccount(context.Background(), "acc-nonexistent")
        
        assert.NoError(t, err)
        assert.Nil(t, result)
    })
}
```

---

## 5. Code Generation

### 5.1 OpenAPI to Go

Use `oapi-codegen` to generate types and server interfaces:

```bash
oapi-codegen -generate types,chi-server -package api api/openapi.yaml > internal/api/api.gen.go
```

**Configuration file (.oapi-codegen.yaml):**
```yaml
package: api
output: internal/api/api.gen.go
generate:
  - types
  - chi-server
  - spec
```

### 5.2 Mock Generation

Use `mockery` to generate mocks from interfaces:

```bash
mockery --name=AccountRepository --dir=internal/repository --output=internal/repository/mocks
```

---

## 6. Linting & Formatting

### 6.1 Tools

| Tool | Purpose |
|------|---------|
| gofmt | Standard formatting |
| goimports | Import management |
| golangci-lint | Comprehensive linting |

### 6.2 Configuration

**.golangci.yml:**
```yaml
linters:
  enable:
    - errcheck
    - gosimple
    - govet
    - ineffassign
    - staticcheck
    - unused
    - gofmt
    - goimports
    - misspell
    - unconvert
    - unparam
    - gocritic
    - revive

linters-settings:
  goimports:
    local-prefixes: myapi
  revive:
    rules:
      - name: exported
        arguments:
          - checkPrivateReceivers
          - sayRepetitiveInsteadOfStutters

issues:
  exclude-rules:
    - path: _test\.go
      linters:
        - errcheck
```

---

## 7. Docker Configuration

### 7.1 Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

# ============ Build ============
FROM golang:1.22-alpine AS builder
WORKDIR /app

# Dependencies
COPY go.mod go.sum ./
RUN go mod download

# Build
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /server ./cmd/server

# ============ Development ============
FROM golang:1.22-alpine AS development
WORKDIR /app

RUN go install github.com/cosmtrek/air@latest

COPY go.mod go.sum ./
RUN go mod download

COPY . .

EXPOSE 8080
CMD ["air", "-c", ".air.toml"]

# ============ Production ============
FROM alpine:3.19 AS production

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY --from=builder /server /server

USER appuser

EXPOSE 8080
CMD ["/server"]
```

### 7.2 Air Configuration (Hot Reload)

**.air.toml:**
```toml
root = "."
tmp_dir = "tmp"

[build]
cmd = "go build -o ./tmp/server ./cmd/server"
bin = "./tmp/server"
include_ext = ["go", "yaml"]
exclude_dir = ["tmp", "vendor", "test"]

[log]
time = true

[misc]
clean_on_exit = true
```

### 7.3 Docker Compose Service

```yaml
services:
  api:
    build:
      context: .
      dockerfile: docker/Dockerfile
      target: development
    ports:
      - "8080:8080"
    volumes:
      - .:/app
      - go-modules:/go/pkg/mod
    environment:
      - DATABASE_URL=postgres://app:app@db:5432/appdb?sslmode=disable
      - DOWNSTREAM_API_URL=http://wiremock:8080
      - LOG_LEVEL=debug
    depends_on:
      db:
        condition: service_healthy

volumes:
  go-modules:
```

---

## 8. Makefile

```makefile
.PHONY: all init deps run stop clean lint fmt test build

DOCKER_COMPOSE = docker compose -f docker/docker-compose.yml

# Default target
all: lint test build

# === Setup ===

init:
	@echo "Initialising project..."
	$(DOCKER_COMPOSE) pull
	$(MAKE) deps

deps:
	$(DOCKER_COMPOSE) run --rm api go mod download

# === Development ===

run:
	$(DOCKER_COMPOSE) up

run-deps:
	$(DOCKER_COMPOSE) up -d db wiremock

stop:
	$(DOCKER_COMPOSE) down

clean:
	$(DOCKER_COMPOSE) down -v --remove-orphans
	rm -rf ./bin ./tmp

# === Code Quality ===

lint:
	$(DOCKER_COMPOSE) run --rm api golangci-lint run ./...
	$(MAKE) spec-lint

fmt:
	$(DOCKER_COMPOSE) run --rm api gofmt -w .
	$(DOCKER_COMPOSE) run --rm api goimports -w -local myapi .

fmt-check:
	$(DOCKER_COMPOSE) run --rm api test -z "$$(gofmt -l .)"

# === Testing ===

test:
	$(DOCKER_COMPOSE) run --rm api go test ./internal/... -v -cover

test-bdd:
	$(DOCKER_COMPOSE) run --rm api go test ./test/features/... -v

test-contract:
	$(DOCKER_COMPOSE) run --rm api go test ./test/contracts/... -v

test-int:
	$(DOCKER_COMPOSE) run --rm api go test ./test/integration/... -v -tags=integration

test-all: test test-bdd test-contract test-int

# === Build ===

build:
	$(DOCKER_COMPOSE) run --rm api go build -o ./bin/server ./cmd/server

docker-build:
	docker build -t my-api:latest -f docker/Dockerfile --target production .

# === API Specification ===

spec-lint:
	docker run --rm -v $$(pwd)/api:/api stoplight/spectral lint /api/openapi.yaml

spec-gen:
	$(DOCKER_COMPOSE) run --rm api oapi-codegen -generate types,chi-server -package api api/openapi.yaml > internal/api/api.gen.go

spec-docs:
	docker run --rm -v $$(pwd)/api:/api -v $$(pwd)/docs:/docs redocly/cli build-docs /api/openapi.yaml -o /docs/index.html

# === Mocks ===

mocks:
	$(DOCKER_COMPOSE) run --rm api mockery --all --dir=internal --output=internal/mocks
```

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | YYYY-MM-DD | [Author] | Initial release |
