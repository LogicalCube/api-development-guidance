# Next.js API Practices

**Document Owner:** [Team Name]  
**Last Updated:** [Date]  
**Version:** 1.0

---

## 1. Overview

### 1.1 Purpose

This document provides Next.js/TypeScript-specific guidance for building APIs. It supplements the language-agnostic **API Development Practices & Tooling** document.

### 1.2 When to Use Next.js for APIs

Next.js is appropriate for:

- Backend-for-Frontend (BFF) APIs serving React/Next.js frontends
- Lightweight APIs with moderate traffic
- APIs requiring server-side rendering integration
- Rapid prototyping and iteration

Consider Go or C# for high-throughput, compute-intensive APIs.

---

## 2. Framework & Architecture

### 2.1 API Routes

Use the Next.js App Router (preferred) or Pages Router for API endpoints:

**App Router (Next.js 13+):**
```
app/
└── api/
    └── accounts/
        ├── route.ts                    # GET /api/accounts, POST /api/accounts
        └── [accountId]/
            └── route.ts                # GET /api/accounts/:accountId
```

**Route Handler Example:**
```typescript
// app/api/accounts/[accountId]/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { getAccount } from '@/services/account-service';
import { withErrorHandling } from '@/lib/middleware';

export async function GET(
  request: NextRequest,
  { params }: { params: { accountId: string } }
) {
  const account = await getAccount(params.accountId);
  
  if (!account) {
    return NextResponse.json(
      {
        type: 'https://api.example.com/problems/not-found',
        title: 'Not Found',
        status: 404,
        detail: `Account ${params.accountId} not found`,
      },
      { status: 404 }
    );
  }
  
  return NextResponse.json(account);
}
```

### 2.2 Project Architecture

Follow a layered architecture:

```
src/
├── app/
│   └── api/                    # API route handlers (thin layer)
├── services/                   # Business logic
├── repositories/               # Data access
├── models/                     # TypeScript types/interfaces
├── lib/                        # Shared utilities
│   ├── middleware/             # Request/response middleware
│   ├── errors/                 # Custom error classes
│   └── validation/             # Request validation (Zod)
└── generated/                  # OpenAPI-generated types
```

### 2.3 Validation

Use Zod for request validation:

```typescript
// lib/validation/account.ts
import { z } from 'zod';

export const createAccountSchema = z.object({
  accountName: z.string().min(1).max(100),
  accountType: z.enum(['EVERYDAY', 'SAVINGS', 'TERM_DEPOSIT']),
  initialDeposit: z.number().positive().optional(),
});

export type CreateAccountRequest = z.infer<typeof createAccountSchema>;
```

```typescript
// app/api/accounts/route.ts
import { createAccountSchema } from '@/lib/validation/account';

export async function POST(request: NextRequest) {
  const body = await request.json();
  const result = createAccountSchema.safeParse(body);
  
  if (!result.success) {
    return NextResponse.json(
      {
        type: 'https://api.example.com/problems/validation-error',
        title: 'Validation Error',
        status: 400,
        errors: result.error.issues.map(issue => ({
          field: issue.path.join('.'),
          code: issue.code,
          message: issue.message,
        })),
      },
      { status: 400 }
    );
  }
  
  // Process valid request...
}
```

---

## 3. Project Structure

```
my-nextjs-api/
├── .github/
│   └── workflows/
│       └── ci.yml
├── api/                        # OpenAPI specifications
│   └── openapi.yaml
├── src/
│   ├── app/
│   │   ├── api/                # API routes
│   │   └── layout.tsx
│   ├── services/               # Business logic
│   ├── repositories/           # Data access
│   ├── models/                 # TypeScript types
│   ├── lib/                    # Utilities
│   └── generated/              # Generated code
├── test/
│   ├── features/               # BDD feature files
│   ├── step-definitions/       # Cucumber step definitions
│   ├── contracts/              # Pact contracts
│   ├── unit/                   # Unit tests
│   └── fixtures/               # Test data
├── mocks/                      # WireMock stubs
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── Makefile
├── package.json
├── tsconfig.json
├── jest.config.js
├── cucumber.js                 # Cucumber configuration
└── README.md
```

---

## 4. Testing

### 4.1 Testing Stack

| Type | Tool |
|------|------|
| Unit Tests | Jest |
| BDD / Behaviour Tests | Cucumber.js with jest-cucumber |
| Contract Tests | Pact JS |
| API Testing | Supertest |
| Mocking | Jest mocks, MSW (Mock Service Worker) |

### 4.2 BDD with Cucumber

**Feature file:**
```gherkin
# test/features/accounts.feature
Feature: Account Management

  Scenario: Successfully retrieve account balance
    Given I am authenticated as customer "cust-123"
    And an account "acc-456" exists with balance 1500.00 AUD
    When I request GET "/api/accounts/acc-456"
    Then the response status should be 200
    And the response body should match:
      | field            | value   |
      | id               | acc-456 |
      | balance.amount   | 1500.00 |
      | balance.currency | AUD     |

  Scenario: Account not found
    Given I am authenticated as customer "cust-123"
    When I request GET "/api/accounts/acc-nonexistent"
    Then the response status should be 404
    And the response body should have type "https://api.example.com/problems/not-found"
```

**Step definitions:**
```typescript
// test/step-definitions/accounts.steps.ts
import { Given, When, Then } from '@cucumber/cucumber';
import { expect } from '@jest/globals';
import request from 'supertest';
import { createServer } from 'http';
import { parse } from 'url';
import next from 'next';

let app: any;
let response: request.Response;
let authToken: string;

Given('I am authenticated as customer {string}', async (customerId: string) => {
  authToken = await generateTestToken(customerId);
});

Given('an account {string} exists with balance {float} {word}', 
  async (accountId: string, amount: number, currency: string) => {
    await seedTestAccount({ id: accountId, balance: { amount, currency } });
  }
);

When('I request GET {string}', async (path: string) => {
  response = await request(app)
    .get(path)
    .set('Authorization', `Bearer ${authToken}`);
});

Then('the response status should be {int}', (status: number) => {
  expect(response.status).toBe(status);
});

Then('the response body should match:', (dataTable: any) => {
  const expected = dataTable.rowsHash();
  for (const [field, value] of Object.entries(expected)) {
    const actual = getNestedValue(response.body, field);
    expect(String(actual)).toBe(value);
  }
});
```

### 4.3 Contract Testing with Pact

**Consumer test:**
```typescript
// test/contracts/account-api.consumer.spec.ts
import { PactV3, MatchersV3 } from '@pact-foundation/pact';
import { AccountClient } from '@/clients/account-client';

const { like, eachLike } = MatchersV3;

const provider = new PactV3({
  consumer: 'WebApp',
  provider: 'AccountsAPI',
});

describe('Account API Consumer Contract', () => {
  it('returns account details', async () => {
    await provider
      .given('account acc-456 exists')
      .uponReceiving('a request for account details')
      .withRequest({
        method: 'GET',
        path: '/api/accounts/acc-456',
        headers: {
          Authorization: like('Bearer token'),
        },
      })
      .willRespondWith({
        status: 200,
        headers: {
          'Content-Type': 'application/json',
        },
        body: {
          id: 'acc-456',
          accountName: like('Everyday Access'),
          balance: {
            amount: like(1500.0),
            currency: 'AUD',
          },
        },
      });

    await provider.executeTest(async (mockServer) => {
      const client = new AccountClient(mockServer.url);
      const account = await client.getAccount('acc-456');
      
      expect(account.id).toBe('acc-456');
      expect(account.balance.currency).toBe('AUD');
    });
  });
});
```

### 4.4 Unit Tests

```typescript
// test/unit/services/account-service.test.ts
import { getAccount, createAccount } from '@/services/account-service';
import { accountRepository } from '@/repositories/account-repository';

jest.mock('@/repositories/account-repository');

describe('AccountService', () => {
  describe('getAccount', () => {
    it('returns account when found', async () => {
      const mockAccount = { id: 'acc-123', accountName: 'Test' };
      (accountRepository.findById as jest.Mock).mockResolvedValue(mockAccount);
      
      const result = await getAccount('acc-123');
      
      expect(result).toEqual(mockAccount);
      expect(accountRepository.findById).toHaveBeenCalledWith('acc-123');
    });
    
    it('returns null when not found', async () => {
      (accountRepository.findById as jest.Mock).mockResolvedValue(null);
      
      const result = await getAccount('acc-nonexistent');
      
      expect(result).toBeNull();
    });
  });
});
```

---

## 5. Code Generation

### 5.1 OpenAPI to TypeScript

Use `openapi-typescript` to generate types from the OpenAPI spec:

```bash
npx openapi-typescript api/openapi.yaml -o src/generated/api-types.ts
```

**Usage:**
```typescript
import type { components, paths } from '@/generated/api-types';

type Account = components['schemas']['Account'];
type GetAccountResponse = paths['/accounts/{accountId}']['get']['responses']['200']['content']['application/json'];
```

### 5.2 Zod Schema Generation

Use `openapi-zod-client` to generate Zod schemas:

```bash
npx openapi-zod-client api/openapi.yaml -o src/generated/api-schemas.ts
```

---

## 6. Linting & Formatting

### 6.1 Tools

| Tool | Purpose |
|------|---------|
| ESLint | Code linting |
| Prettier | Code formatting |
| typescript-eslint | TypeScript-specific rules |

### 6.2 Configuration

**eslint.config.js:**
```javascript
import eslint from '@eslint/js';
import tseslint from 'typescript-eslint';
import prettier from 'eslint-config-prettier';

export default tseslint.config(
  eslint.configs.recommended,
  ...tseslint.configs.recommended,
  prettier,
  {
    rules: {
      '@typescript-eslint/no-unused-vars': 'error',
      '@typescript-eslint/explicit-function-return-type': 'warn',
    },
  }
);
```

**.prettierrc:**
```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2
}
```

---

## 7. Docker Configuration

### 7.1 Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

# ============ Dependencies ============
FROM node:20-alpine AS deps
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

# ============ Development ============
FROM node:20-alpine AS development
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

ENV NODE_ENV=development
ENV NEXT_TELEMETRY_DISABLED=1

EXPOSE 3000
CMD ["npm", "run", "dev"]

# ============ Builder ============
FROM node:20-alpine AS builder
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

# ============ Production ============
FROM node:20-alpine AS production
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000
ENV PORT=3000

CMD ["node", "server.js"]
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
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules
      - /app/.next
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
	$(DOCKER_COMPOSE) run --rm api npm ci

# === Development ===

run:
	$(DOCKER_COMPOSE) up

run-deps:
	$(DOCKER_COMPOSE) up -d db wiremock

stop:
	$(DOCKER_COMPOSE) down

clean:
	$(DOCKER_COMPOSE) down -v --remove-orphans
	rm -rf .next node_modules

# === Code Quality ===

lint:
	$(DOCKER_COMPOSE) run --rm api npm run lint
	$(MAKE) spec-lint

fmt:
	$(DOCKER_COMPOSE) run --rm api npm run format

fmt-check:
	$(DOCKER_COMPOSE) run --rm api npm run format:check

# === Testing ===

test:
	$(DOCKER_COMPOSE) run --rm api npm test

test-bdd:
	$(DOCKER_COMPOSE) run --rm api npm run test:bdd

test-contract:
	$(DOCKER_COMPOSE) run --rm api npm run test:contract

test-int:
	$(DOCKER_COMPOSE) run --rm api npm run test:integration

test-all: test test-bdd test-contract test-int

# === Build ===

build:
	$(DOCKER_COMPOSE) run --rm api npm run build

docker-build:
	docker build -t my-api:latest -f docker/Dockerfile --target production .

# === API Specification ===

spec-lint:
	docker run --rm -v $$(pwd)/api:/api stoplight/spectral lint /api/openapi.yaml

spec-gen:
	$(DOCKER_COMPOSE) run --rm api npx openapi-typescript api/openapi.yaml -o src/generated/api-types.ts

spec-docs:
	docker run --rm -v $$(pwd)/api:/api -v $$(pwd)/docs:/docs redocly/cli build-docs /api/openapi.yaml -o /docs/index.html
```

---

## 9. package.json Scripts

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint . --ext .ts,.tsx",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "test": "jest --testPathPattern=test/unit",
    "test:bdd": "cucumber-js",
    "test:contract": "jest --testPathPattern=test/contracts",
    "test:integration": "jest --testPathPattern=test/integration",
    "test:all": "npm run test && npm run test:bdd && npm run test:contract"
  }
}
```

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | YYYY-MM-DD | [Author] | Initial release |
