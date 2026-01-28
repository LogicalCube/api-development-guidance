# Python API Practices

**Document Owner:** [Team Name]  
**Last Updated:** [Date]  
**Version:** 1.0

---

## 1. Overview

### 1.1 Purpose

This document provides Python-specific guidance for building APIs. It supplements the language-agnostic **API Development Practices & Tooling** document.

### 1.2 When to Use Python for APIs

Python is appropriate for:

- Data-intensive APIs with pandas/numpy processing
- Machine learning model serving
- APIs integrating with data science workflows
- Rapid prototyping

Consider Go for high-throughput, low-latency requirements.

---

## 2. Framework & Architecture

### 2.1 FastAPI (Preferred)

FastAPI is the preferred framework for Python APIs due to:

- Automatic OpenAPI documentation
- Built-in request validation with Pydantic
- Async support
- High performance (comparable to Node.js/Go)

**Basic structure:**
```python
# src/main.py
from fastapi import FastAPI
from src.routers import accounts, transactions
from src.middleware.error_handler import error_handler_middleware

app = FastAPI(
    title="Accounts API",
    version="1.0.0",
    docs_url="/docs",
    openapi_url="/api/openapi.json"
)

app.middleware("http")(error_handler_middleware)

app.include_router(accounts.router, prefix="/api/v1/accounts", tags=["accounts"])
app.include_router(transactions.router, prefix="/api/v1/transactions", tags=["transactions"])
```

### 2.2 Router Example

```python
# src/routers/accounts.py
from fastapi import APIRouter, HTTPException, Depends
from src.models.account import Account, CreateAccountRequest
from src.services.account_service import AccountService
from src.dependencies import get_account_service, get_current_user

router = APIRouter()

@router.get("/{account_id}", response_model=Account)
async def get_account(
    account_id: str,
    current_user: dict = Depends(get_current_user),
    account_service: AccountService = Depends(get_account_service)
):
    account = await account_service.get_account(account_id)
    
    if not account:
        raise HTTPException(
            status_code=404,
            detail={
                "type": "https://api.example.com/problems/not-found",
                "title": "Not Found",
                "detail": f"Account {account_id} not found"
            }
        )
    
    return account

@router.post("/", response_model=Account, status_code=201)
async def create_account(
    request: CreateAccountRequest,
    current_user: dict = Depends(get_current_user),
    account_service: AccountService = Depends(get_account_service)
):
    return await account_service.create_account(request, current_user["id"])
```

### 2.3 Pydantic Models

```python
# src/models/account.py
from pydantic import BaseModel, Field
from decimal import Decimal
from datetime import datetime
from enum import Enum

class Currency(str, Enum):
    AUD = "AUD"
    USD = "USD"
    NZD = "NZD"

class AccountType(str, Enum):
    EVERYDAY = "EVERYDAY"
    SAVINGS = "SAVINGS"
    TERM_DEPOSIT = "TERM_DEPOSIT"

class Balance(BaseModel):
    amount: Decimal = Field(..., ge=0, description="Account balance")
    currency: Currency = Currency.AUD

class Account(BaseModel):
    id: str
    account_name: str = Field(..., min_length=1, max_length=100, alias="accountName")
    account_type: AccountType = Field(..., alias="accountType")
    balance: Balance
    created_at: datetime = Field(..., alias="createdAt")
    
    class Config:
        populate_by_name = True

class CreateAccountRequest(BaseModel):
    account_name: str = Field(..., min_length=1, max_length=100, alias="accountName")
    account_type: AccountType = Field(..., alias="accountType")
    initial_deposit: Decimal | None = Field(None, ge=0, alias="initialDeposit")
    
    class Config:
        populate_by_name = True
```

### 2.4 Dependency Injection

```python
# src/dependencies.py
from fastapi import Depends, HTTPException, Header
from src.services.account_service import AccountService
from src.repositories.account_repository import AccountRepository
from src.db import get_db_session

async def get_current_user(authorization: str = Header(...)):
    if not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Invalid authorization header")
    
    token = authorization[7:]
    # Validate token and extract user...
    return {"id": "cust-123", "roles": ["customer"]}

def get_account_repository(db = Depends(get_db_session)):
    return AccountRepository(db)

def get_account_service(repo: AccountRepository = Depends(get_account_repository)):
    return AccountService(repo)
```

---

## 3. Project Structure

```
my-python-api/
├── .github/
│   └── workflows/
│       └── ci.yml
├── api/                        # OpenAPI specifications
│   └── openapi.yaml
├── src/
│   ├── __init__.py
│   ├── main.py                 # FastAPI application
│   ├── routers/                # API route handlers
│   │   ├── __init__.py
│   │   └── accounts.py
│   ├── services/               # Business logic
│   │   ├── __init__.py
│   │   └── account_service.py
│   ├── repositories/           # Data access
│   │   ├── __init__.py
│   │   └── account_repository.py
│   ├── models/                 # Pydantic models
│   │   ├── __init__.py
│   │   └── account.py
│   ├── middleware/             # Middleware
│   │   └── error_handler.py
│   ├── dependencies.py         # Dependency injection
│   └── db.py                   # Database connection
├── test/
│   ├── features/               # BDD feature files
│   ├── step_definitions/       # Behave step definitions
│   ├── contracts/              # Pact contracts
│   ├── unit/                   # Unit tests
│   ├── conftest.py             # Pytest fixtures
│   └── fixtures/               # Test data
├── mocks/                      # WireMock stubs
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── Makefile
├── pyproject.toml              # Project config (Poetry/PEP 517)
├── requirements.txt            # For Docker builds
├── requirements-dev.txt        # Dev dependencies
└── README.md
```

---

## 4. Testing

### 4.1 Testing Stack

| Type | Tool |
|------|------|
| Unit Tests | pytest |
| BDD / Behaviour Tests | behave |
| Contract Tests | Pact Python |
| API Testing | httpx (async) / TestClient |
| Mocking | pytest-mock, responses |

### 4.2 BDD with Behave

**Feature file:**
```gherkin
# test/features/accounts.feature
Feature: Account Management

  Scenario: Successfully retrieve account balance
    Given I am authenticated as customer "cust-123"
    And an account "acc-456" exists with balance 1500.00 AUD
    When I request the account details for "acc-456"
    Then the response status should be 200
    And the response should contain:
      | field            | value   |
      | id               | acc-456 |
      | balance.amount   | 1500.00 |
      | balance.currency | AUD     |

  Scenario: Account not found
    Given I am authenticated as customer "cust-123"
    When I request the account details for "acc-nonexistent"
    Then the response status should be 404
```

**Step definitions:**
```python
# test/step_definitions/accounts_steps.py
from behave import given, when, then
from fastapi.testclient import TestClient
from src.main import app
from test.fixtures.accounts import create_test_account

client = TestClient(app)

@given('I am authenticated as customer "{customer_id}"')
def step_authenticated(context, customer_id):
    context.auth_token = generate_test_token(customer_id)

@given('an account "{account_id}" exists with balance {amount:f} {currency}')
def step_account_exists(context, account_id, amount, currency):
    create_test_account(
        id=account_id,
        balance={"amount": amount, "currency": currency}
    )

@when('I request the account details for "{account_id}"')
def step_request_account(context, account_id):
    context.response = client.get(
        f"/api/v1/accounts/{account_id}",
        headers={"Authorization": f"Bearer {context.auth_token}"}
    )

@then('the response status should be {status:d}')
def step_check_status(context, status):
    assert context.response.status_code == status

@then('the response should contain')
def step_check_response(context):
    body = context.response.json()
    for row in context.table:
        field, expected = row["field"], row["value"]
        actual = get_nested_value(body, field)
        assert str(actual) == expected, f"{field}: expected {expected}, got {actual}"
```

### 4.3 Contract Testing with Pact

**Provider verification:**
```python
# test/contracts/test_provider.py
import pytest
from pact import Verifier
from src.main import app
from fastapi.testclient import TestClient
import subprocess

@pytest.fixture(scope="module")
def provider_server():
    # Start the provider in background
    process = subprocess.Popen(["uvicorn", "src.main:app", "--port", "8080"])
    yield "http://localhost:8080"
    process.terminate()

def test_provider_against_consumer_contracts(provider_server):
    verifier = Verifier(
        provider="AccountsAPI",
        provider_base_url=provider_server
    )
    
    success, logs = verifier.verify_pacts(
        pact_url="./test/contracts/pacts/",
        provider_states_setup_url=f"{provider_server}/_pact/provider-states"
    )
    
    assert success == 0
```

**Provider states endpoint:**
```python
# src/routers/pact.py (only in test environment)
from fastapi import APIRouter
from test.fixtures.accounts import create_test_account, clear_test_data

router = APIRouter()

@router.post("/_pact/provider-states")
async def setup_provider_state(request: dict):
    state = request.get("state")
    
    if state == "account acc-456 exists":
        create_test_account(id="acc-456", balance={"amount": 1500.00, "currency": "AUD"})
    
    return {"result": state}
```

### 4.4 Unit Tests with pytest

```python
# test/unit/services/test_account_service.py
import pytest
from unittest.mock import AsyncMock, MagicMock
from src.services.account_service import AccountService
from src.models.account import Account, Balance

@pytest.fixture
def mock_repository():
    return MagicMock()

@pytest.fixture
def account_service(mock_repository):
    return AccountService(mock_repository)

class TestAccountService:
    
    @pytest.mark.asyncio
    async def test_get_account_returns_account_when_found(self, account_service, mock_repository):
        expected = Account(
            id="acc-123",
            account_name="Test Account",
            account_type="EVERYDAY",
            balance=Balance(amount=1500, currency="AUD"),
            created_at="2024-01-01T00:00:00Z"
        )
        mock_repository.find_by_id = AsyncMock(return_value=expected)
        
        result = await account_service.get_account("acc-123")
        
        assert result == expected
        mock_repository.find_by_id.assert_called_once_with("acc-123")
    
    @pytest.mark.asyncio
    async def test_get_account_returns_none_when_not_found(self, account_service, mock_repository):
        mock_repository.find_by_id = AsyncMock(return_value=None)
        
        result = await account_service.get_account("acc-nonexistent")
        
        assert result is None
```

---

## 5. Code Generation

### 5.1 OpenAPI to Pydantic

Use `datamodel-code-generator` to generate Pydantic models from OpenAPI:

```bash
datamodel-codegen \
  --input api/openapi.yaml \
  --output src/generated/models.py \
  --input-file-type openapi \
  --output-model-type pydantic_v2.BaseModel
```

### 5.2 FastAPI Code Generation

Use `fastapi-code-generator` to generate route stubs:

```bash
fastapi-codegen \
  --input api/openapi.yaml \
  --output src/generated
```

---

## 6. Linting & Formatting

### 6.1 Tools

| Tool | Purpose |
|------|---------|
| Ruff | Fast linting and formatting (replaces Black, isort, Flake8) |
| mypy | Static type checking |

### 6.2 Configuration

**pyproject.toml:**
```toml
[tool.ruff]
line-length = 100
target-version = "py311"

[tool.ruff.lint]
select = [
    "E",   # pycodestyle errors
    "W",   # pycodestyle warnings
    "F",   # Pyflakes
    "I",   # isort
    "B",   # flake8-bugbear
    "C4",  # flake8-comprehensions
    "UP",  # pyupgrade
]
ignore = ["E501"]  # line too long (handled by formatter)

[tool.ruff.lint.isort]
known-first-party = ["src"]

[tool.mypy]
python_version = "3.11"
strict = true
ignore_missing_imports = true
```

---

## 7. Docker Configuration

### 7.1 Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

# ============ Base ============
FROM python:3.11-slim AS base
WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# ============ Dependencies ============
FROM base AS deps

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ============ Development ============
FROM deps AS development

COPY requirements-dev.txt .
RUN pip install --no-cache-dir -r requirements-dev.txt

COPY . .

EXPOSE 8080
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8080", "--reload"]

# ============ Production ============
FROM deps AS production

RUN addgroup --system --gid 1001 appgroup
RUN adduser --system --uid 1001 appuser

COPY --chown=appuser:appgroup src/ ./src/

USER appuser

EXPOSE 8080
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8080", "--workers", "4"]
```

### 7.2 Docker Compose Service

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
    environment:
      - DATABASE_URL=postgres://app:app@db:5432/appdb
      - DOWNSTREAM_API_URL=http://wiremock:8080
      - LOG_LEVEL=debug
    depends_on:
      db:
        condition: service_healthy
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
	$(DOCKER_COMPOSE) run --rm api pip install -r requirements.txt -r requirements-dev.txt

# === Development ===

run:
	$(DOCKER_COMPOSE) up

run-deps:
	$(DOCKER_COMPOSE) up -d db wiremock

stop:
	$(DOCKER_COMPOSE) down

clean:
	$(DOCKER_COMPOSE) down -v --remove-orphans
	find . -type d -name __pycache__ -exec rm -rf {} +
	find . -type d -name .pytest_cache -exec rm -rf {} +
	find . -type d -name .mypy_cache -exec rm -rf {} +
	rm -rf .ruff_cache dist build *.egg-info

# === Code Quality ===

lint:
	$(DOCKER_COMPOSE) run --rm api ruff check src test
	$(DOCKER_COMPOSE) run --rm api mypy src
	$(MAKE) spec-lint

fmt:
	$(DOCKER_COMPOSE) run --rm api ruff format src test
	$(DOCKER_COMPOSE) run --rm api ruff check --fix src test

fmt-check:
	$(DOCKER_COMPOSE) run --rm api ruff format --check src test

# === Testing ===

test:
	$(DOCKER_COMPOSE) run --rm api pytest test/unit -v --cov=src

test-bdd:
	$(DOCKER_COMPOSE) run --rm api behave test/features

test-contract:
	$(DOCKER_COMPOSE) run --rm api pytest test/contracts -v

test-int:
	$(DOCKER_COMPOSE) run --rm api pytest test/integration -v

test-all: test test-bdd test-contract test-int

# === Build ===

build:
	$(DOCKER_COMPOSE) run --rm api python -m build

docker-build:
	docker build -t my-api:latest -f docker/Dockerfile --target production .

# === API Specification ===

spec-lint:
	docker run --rm -v $$(pwd)/api:/api stoplight/spectral lint /api/openapi.yaml

spec-gen:
	$(DOCKER_COMPOSE) run --rm api datamodel-codegen \
		--input api/openapi.yaml \
		--output src/generated/models.py \
		--input-file-type openapi

spec-docs:
	docker run --rm -v $$(pwd)/api:/api -v $$(pwd)/docs:/docs redocly/cli build-docs /api/openapi.yaml -o /docs/index.html
```

---

## 9. pyproject.toml

```toml
[project]
name = "my-api"
version = "1.0.0"
description = "Account API Service"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.109.0",
    "uvicorn[standard]>=0.27.0",
    "pydantic>=2.5.0",
    "sqlalchemy>=2.0.0",
    "asyncpg>=0.29.0",
    "httpx>=0.26.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "pytest-asyncio>=0.23.0",
    "pytest-cov>=4.1.0",
    "pytest-mock>=3.12.0",
    "behave>=1.2.6",
    "pact-python>=2.1.0",
    "ruff>=0.1.0",
    "mypy>=1.8.0",
    "datamodel-code-generator>=0.25.0",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["test"]
```

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | YYYY-MM-DD | [Author] | Initial release |
