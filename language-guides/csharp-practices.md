# C# / .NET API Practices

**Document Owner:** [Team Name]  
**Last Updated:** [Date]  
**Version:** 1.0

---

## 1. Overview

### 1.1 Purpose

This document provides C#/.NET-specific guidance for building APIs. It supplements the language-agnostic **API Development Practices & Tooling** document.

### 1.2 When to Use C# for APIs

C#/.NET is appropriate for:

- Enterprise integration with existing .NET ecosystems
- APIs requiring mature enterprise patterns (DI, middleware, etc.)
- Teams with existing C# expertise
- APIs integrating with Azure services

---

## 2. Framework & Architecture

### 2.1 ASP.NET Core Minimal APIs vs Controllers

| Approach | Use Case |
|----------|----------|
| **Minimal APIs** | Simple microservices, quick setup |
| **Controllers** | Complex APIs, team familiarity with MVC patterns |

Both are acceptable. This guide shows Minimal API patterns with Controller examples where relevant.

### 2.2 Minimal API Example

```csharp
// Program.cs
using Microsoft.AspNetCore.Http.HttpResults;
using MyApi.Services;
using MyApi.Models;
using MyApi.Middleware;

var builder = WebApplication.CreateBuilder(args);

// Services
builder.Services.AddScoped<IAccountService, AccountService>();
builder.Services.AddScoped<IAccountRepository, AccountRepository>();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Middleware
app.UseMiddleware<ErrorHandlingMiddleware>();
app.UseMiddleware<RequestLoggingMiddleware>();

// Routes
app.MapGroup("/api/v1/accounts")
   .MapAccountEndpoints()
   .RequireAuthorization();

app.Run();
```

```csharp
// Endpoints/AccountEndpoints.cs
using Microsoft.AspNetCore.Http.HttpResults;
using MyApi.Models;
using MyApi.Services;

public static class AccountEndpoints
{
    public static RouteGroupBuilder MapAccountEndpoints(this RouteGroupBuilder group)
    {
        group.MapGet("/", GetAccounts);
        group.MapGet("/{accountId}", GetAccount);
        group.MapPost("/", CreateAccount);
        group.MapPut("/{accountId}", UpdateAccount);
        group.MapDelete("/{accountId}", DeleteAccount);
        
        return group;
    }
    
    private static async Task<Results<Ok<Account>, NotFound<ProblemDetails>>> GetAccount(
        string accountId,
        IAccountService accountService,
        HttpContext httpContext)
    {
        var account = await accountService.GetAccountAsync(accountId);
        
        if (account is null)
        {
            return TypedResults.NotFound(new ProblemDetails
            {
                Type = "https://api.example.com/problems/not-found",
                Title = "Not Found",
                Status = StatusCodes.Status404NotFound,
                Detail = $"Account {accountId} not found",
                Instance = httpContext.Request.Path
            });
        }
        
        return TypedResults.Ok(account);
    }
    
    private static async Task<Results<Created<Account>, ValidationProblem>> CreateAccount(
        CreateAccountRequest request,
        IAccountService accountService,
        HttpContext httpContext)
    {
        var validationResult = request.Validate();
        if (!validationResult.IsValid)
        {
            return TypedResults.ValidationProblem(validationResult.ToDictionary());
        }
        
        var account = await accountService.CreateAccountAsync(request);
        
        return TypedResults.Created($"/api/v1/accounts/{account.Id}", account);
    }
}
```

### 2.3 Controller-Based Example

```csharp
// Controllers/AccountsController.cs
using Microsoft.AspNetCore.Mvc;
using MyApi.Models;
using MyApi.Services;

namespace MyApi.Controllers;

[ApiController]
[Route("api/v1/[controller]")]
[Produces("application/json")]
public class AccountsController : ControllerBase
{
    private readonly IAccountService _accountService;
    
    public AccountsController(IAccountService accountService)
    {
        _accountService = accountService;
    }
    
    [HttpGet("{accountId}")]
    [ProducesResponseType(typeof(Account), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ProblemDetails), StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetAccount(string accountId)
    {
        var account = await _accountService.GetAccountAsync(accountId);
        
        if (account is null)
        {
            return NotFound(new ProblemDetails
            {
                Type = "https://api.example.com/problems/not-found",
                Title = "Not Found",
                Status = StatusCodes.Status404NotFound,
                Detail = $"Account {accountId} not found",
                Instance = Request.Path
            });
        }
        
        return Ok(account);
    }
    
    [HttpPost]
    [ProducesResponseType(typeof(Account), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ValidationProblemDetails), StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> CreateAccount([FromBody] CreateAccountRequest request)
    {
        var account = await _accountService.CreateAccountAsync(request);
        return CreatedAtAction(nameof(GetAccount), new { accountId = account.Id }, account);
    }
}
```

### 2.4 Domain Models

```csharp
// Models/Account.cs
using System.Text.Json.Serialization;

namespace MyApi.Models;

public record Account
{
    public required string Id { get; init; }
    
    [JsonPropertyName("accountName")]
    public required string AccountName { get; init; }
    
    [JsonPropertyName("accountType")]
    public required AccountType AccountType { get; init; }
    
    public required Balance Balance { get; init; }
    
    [JsonPropertyName("createdAt")]
    public required DateTime CreatedAt { get; init; }
}

public record Balance
{
    public required decimal Amount { get; init; }
    public required Currency Currency { get; init; }
}

[JsonConverter(typeof(JsonStringEnumConverter))]
public enum AccountType
{
    Everyday,
    Savings,
    TermDeposit
}

[JsonConverter(typeof(JsonStringEnumConverter))]
public enum Currency
{
    AUD,
    USD,
    NZD
}
```

### 2.5 Request Validation with FluentValidation

```csharp
// Models/CreateAccountRequest.cs
using FluentValidation;

namespace MyApi.Models;

public record CreateAccountRequest
{
    public required string AccountName { get; init; }
    public required AccountType AccountType { get; init; }
    public decimal? InitialDeposit { get; init; }
}

public class CreateAccountRequestValidator : AbstractValidator<CreateAccountRequest>
{
    public CreateAccountRequestValidator()
    {
        RuleFor(x => x.AccountName)
            .NotEmpty().WithMessage("Account name is required")
            .MaximumLength(100).WithMessage("Account name must not exceed 100 characters");
        
        RuleFor(x => x.AccountType)
            .IsInEnum().WithMessage("Invalid account type");
        
        RuleFor(x => x.InitialDeposit)
            .GreaterThanOrEqualTo(0).When(x => x.InitialDeposit.HasValue)
            .WithMessage("Initial deposit must be positive");
    }
}
```

---

## 3. Project Structure

```
MyApi/
├── .github/
│   └── workflows/
│       └── ci.yml
├── api/                            # OpenAPI specifications
│   └── openapi.yaml
├── src/
│   └── MyApi/
│       ├── Controllers/            # (if using controllers)
│       │   └── AccountsController.cs
│       ├── Endpoints/              # (if using minimal APIs)
│       │   └── AccountEndpoints.cs
│       ├── Services/               # Business logic
│       │   ├── IAccountService.cs
│       │   └── AccountService.cs
│       ├── Repositories/           # Data access
│       │   ├── IAccountRepository.cs
│       │   └── AccountRepository.cs
│       ├── Models/                 # Domain models and DTOs
│       │   └── Account.cs
│       ├── Middleware/             # Custom middleware
│       │   └── ErrorHandlingMiddleware.cs
│       ├── Generated/              # Generated code from OpenAPI
│       ├── Program.cs
│       └── MyApi.csproj
├── tests/
│   ├── MyApi.Tests.Unit/
│   │   └── Services/
│   ├── MyApi.Tests.BDD/
│   │   ├── Features/               # SpecFlow feature files
│   │   └── StepDefinitions/
│   ├── MyApi.Tests.Contract/
│   │   └── Pacts/
│   └── MyApi.Tests.Integration/
├── mocks/                          # WireMock stubs
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── Makefile
├── MyApi.sln
└── README.md
```

---

## 4. Testing

### 4.1 Testing Stack

| Type | Tool |
|------|------|
| Unit Tests | xUnit |
| BDD / Behaviour Tests | SpecFlow |
| Contract Tests | PactNet |
| Assertions | FluentAssertions |
| Mocking | Moq, NSubstitute |
| Integration Tests | WebApplicationFactory |

### 4.2 BDD with SpecFlow

**Feature file:**
```gherkin
# tests/MyApi.Tests.BDD/Features/Accounts.feature
Feature: Account Management

  Scenario: Successfully retrieve account balance
    Given I am authenticated as customer "cust-123"
    And an account "acc-456" exists with balance 1500.00 AUD
    When I request GET "/api/v1/accounts/acc-456"
    Then the response status should be 200
    And the response should contain:
      | Field            | Value   |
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
```csharp
// tests/MyApi.Tests.BDD/StepDefinitions/AccountSteps.cs
using System.Net;
using System.Net.Http.Json;
using System.Text.Json;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc.Testing;
using TechTalk.SpecFlow;
using TechTalk.SpecFlow.Assist;
using MyApi.Models;
using MyApi.Tests.BDD.Fixtures;

namespace MyApi.Tests.BDD.StepDefinitions;

[Binding]
public class AccountSteps
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly HttpClient _client;
    private HttpResponseMessage? _response;
    private JsonDocument? _responseBody;
    private string _authToken = string.Empty;

    public AccountSteps(WebApplicationFactory<Program> factory)
    {
        _factory = factory;
        _client = _factory.CreateClient();
    }

    [Given(@"I am authenticated as customer ""(.*)""")]
    public void GivenIAmAuthenticatedAsCustomer(string customerId)
    {
        _authToken = TestTokenGenerator.Generate(customerId);
    }

    [Given(@"an account ""(.*)"" exists with balance (.*) (.*)")]
    public async Task GivenAnAccountExistsWithBalance(string accountId, decimal amount, string currency)
    {
        await TestDataSeeder.CreateAccount(new Account
        {
            Id = accountId,
            AccountName = "Test Account",
            AccountType = AccountType.Everyday,
            Balance = new Balance { Amount = amount, Currency = Enum.Parse<Currency>(currency) },
            CreatedAt = DateTime.UtcNow
        });
    }

    [When(@"I request GET ""(.*)""")]
    public async Task WhenIRequestGET(string path)
    {
        _client.DefaultRequestHeaders.Authorization = 
            new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", _authToken);
        
        _response = await _client.GetAsync(path);
        var content = await _response.Content.ReadAsStringAsync();
        _responseBody = JsonDocument.Parse(content);
    }

    [Then(@"the response status should be (.*)")]
    public void ThenTheResponseStatusShouldBe(int statusCode)
    {
        _response.Should().NotBeNull();
        ((int)_response!.StatusCode).Should().Be(statusCode);
    }

    [Then(@"the response should contain:")]
    public void ThenTheResponseShouldContain(Table table)
    {
        _responseBody.Should().NotBeNull();
        
        foreach (var row in table.Rows)
        {
            var field = row["Field"];
            var expected = row["Value"];
            var actual = GetNestedValue(_responseBody!.RootElement, field);
            actual.Should().Be(expected, $"Field '{field}' should match");
        }
    }

    [Then(@"the error type should be ""(.*)""")]
    public void ThenTheErrorTypeShouldBe(string expectedType)
    {
        var actualType = _responseBody!.RootElement.GetProperty("type").GetString();
        actualType.Should().Be(expectedType);
    }

    private static string? GetNestedValue(JsonElement element, string path)
    {
        var parts = path.Split('.');
        var current = element;
        
        foreach (var part in parts)
        {
            if (!current.TryGetProperty(part, out current))
                return null;
        }
        
        return current.ValueKind switch
        {
            JsonValueKind.String => current.GetString(),
            JsonValueKind.Number => current.GetDecimal().ToString(),
            _ => current.ToString()
        };
    }
}
```

**SpecFlow configuration:**
```json
// tests/MyApi.Tests.BDD/specflow.json
{
  "language": {
    "feature": "en"
  },
  "bindingCulture": {
    "name": "en-AU"
  }
}
```

### 4.3 Contract Testing with PactNet

**Provider verification:**
```csharp
// tests/MyApi.Tests.Contract/ProviderTests.cs
using PactNet;
using PactNet.Infrastructure.Outputters;
using Xunit;
using Xunit.Abstractions;
using Microsoft.AspNetCore.Mvc.Testing;
using MyApi.Tests.Contract.Fixtures;

namespace MyApi.Tests.Contract;

public class ProviderTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly ITestOutputHelper _output;
    private readonly WebApplicationFactory<Program> _factory;

    public ProviderTests(ITestOutputHelper output, WebApplicationFactory<Program> factory)
    {
        _output = output;
        _factory = factory;
    }

    [Fact]
    public void EnsureProviderHonoursConsumerContracts()
    {
        var config = new PactVerifierConfig
        {
            Outputters = new List<IOutput> { new XUnitOutput(_output) }
        };

        var pactVerifier = new PactVerifier(config);
        var baseUri = _factory.Server.BaseAddress;

        pactVerifier
            .ServiceProvider("AccountsAPI", baseUri)
            .WithPactBrokerSource(new Uri("https://pact-broker.internal/"))
            .WithProviderStateUrl(new Uri(baseUri, "/_pact/provider-states"))
            .Verify();
    }
}

// Provider states endpoint
// Endpoints/PactEndpoints.cs (only registered in test environment)
public static class PactEndpoints
{
    public static void MapPactEndpoints(this WebApplication app)
    {
        app.MapPost("/_pact/provider-states", async (ProviderState state) =>
        {
            if (state.State == "account acc-456 exists")
            {
                await TestDataSeeder.CreateAccount(TestFixtures.DefaultAccount("acc-456"));
            }
            return Results.Ok();
        });
    }
}

public record ProviderState(string State, Dictionary<string, object>? Params);
```

### 4.4 Unit Tests with xUnit

```csharp
// tests/MyApi.Tests.Unit/Services/AccountServiceTests.cs
using FluentAssertions;
using Moq;
using MyApi.Models;
using MyApi.Repositories;
using MyApi.Services;
using Xunit;

namespace MyApi.Tests.Unit.Services;

public class AccountServiceTests
{
    private readonly Mock<IAccountRepository> _repositoryMock;
    private readonly AccountService _sut;

    public AccountServiceTests()
    {
        _repositoryMock = new Mock<IAccountRepository>();
        _sut = new AccountService(_repositoryMock.Object);
    }

    [Fact]
    public async Task GetAccountAsync_WhenAccountExists_ReturnsAccount()
    {
        // Arrange
        var expected = new Account
        {
            Id = "acc-123",
            AccountName = "Test Account",
            AccountType = AccountType.Everyday,
            Balance = new Balance { Amount = 1500m, Currency = Currency.AUD },
            CreatedAt = DateTime.UtcNow
        };
        
        _repositoryMock
            .Setup(r => r.FindByIdAsync("acc-123"))
            .ReturnsAsync(expected);

        // Act
        var result = await _sut.GetAccountAsync("acc-123");

        // Assert
        result.Should().BeEquivalentTo(expected);
        _repositoryMock.Verify(r => r.FindByIdAsync("acc-123"), Times.Once);
    }

    [Fact]
    public async Task GetAccountAsync_WhenAccountNotFound_ReturnsNull()
    {
        // Arrange
        _repositoryMock
            .Setup(r => r.FindByIdAsync("acc-nonexistent"))
            .ReturnsAsync((Account?)null);

        // Act
        var result = await _sut.GetAccountAsync("acc-nonexistent");

        // Assert
        result.Should().BeNull();
    }
}
```

### 4.5 Integration Tests

```csharp
// tests/MyApi.Tests.Integration/AccountsIntegrationTests.cs
using System.Net;
using System.Net.Http.Json;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc.Testing;
using Xunit;
using MyApi.Models;

namespace MyApi.Tests.Integration;

public class AccountsIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public AccountsIntegrationTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task GetAccount_WhenExists_ReturnsOk()
    {
        // Arrange
        await SeedTestData();

        // Act
        var response = await _client.GetAsync("/api/v1/accounts/acc-123");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);
        var account = await response.Content.ReadFromJsonAsync<Account>();
        account.Should().NotBeNull();
        account!.Id.Should().Be("acc-123");
    }
}
```

---

## 5. Code Generation

### 5.1 OpenAPI to C#

Use `NSwag` or `Microsoft.OpenApi` to generate models and clients:

**NSwag configuration (nswag.json):**
```json
{
  "runtime": "Net80",
  "documentGenerator": {
    "fromDocument": {
      "url": "api/openapi.yaml"
    }
  },
  "codeGenerators": {
    "openApiToCSharpController": {
      "className": "{controller}Api",
      "namespace": "MyApi.Generated",
      "output": "src/MyApi/Generated/Controllers.g.cs"
    },
    "openApiToCSharpClient": {
      "className": "{controller}Client",
      "namespace": "MyApi.Generated",
      "output": "src/MyApi/Generated/Client.g.cs"
    }
  }
}
```

Generate with:
```bash
nswag run nswag.json
```

---

## 6. Linting & Formatting

### 6.1 Tools

| Tool | Purpose |
|------|---------|
| dotnet format | Code formatting |
| StyleCop.Analyzers | Style rules |
| SonarAnalyzer.CSharp | Code quality |

### 6.2 Configuration

**.editorconfig:**
```ini
root = true

[*.cs]
indent_style = space
indent_size = 4
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

# C# formatting
csharp_new_line_before_open_brace = all
csharp_new_line_before_else = true
csharp_new_line_before_catch = true
csharp_new_line_before_finally = true

# Naming
dotnet_naming_rule.private_fields_should_be_camel_case.severity = warning
dotnet_naming_rule.private_fields_should_be_camel_case.symbols = private_fields
dotnet_naming_rule.private_fields_should_be_camel_case.style = camel_case_underscore

dotnet_naming_symbols.private_fields.applicable_kinds = field
dotnet_naming_symbols.private_fields.applicable_accessibilities = private

dotnet_naming_style.camel_case_underscore.capitalization = camel_case
dotnet_naming_style.camel_case_underscore.required_prefix = _

# Analyzers
dotnet_diagnostic.CA1062.severity = warning
dotnet_diagnostic.CA2007.severity = none
```

**Directory.Build.props:**
```xml
<Project>
  <PropertyGroup>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <AnalysisLevel>latest</AnalysisLevel>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
  </PropertyGroup>
  
  <ItemGroup>
    <PackageReference Include="StyleCop.Analyzers" Version="1.2.0-beta.556">
      <PrivateAssets>all</PrivateAssets>
    </PackageReference>
  </ItemGroup>
</Project>
```

---

## 7. Docker Configuration

### 7.1 Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

# ============ Build ============
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Restore
COPY *.sln .
COPY src/MyApi/*.csproj src/MyApi/
RUN dotnet restore

# Build
COPY . .
RUN dotnet build -c Release --no-restore
RUN dotnet publish src/MyApi/MyApi.csproj -c Release -o /app/publish --no-build

# ============ Development ============
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS development
WORKDIR /src

COPY *.sln .
COPY src/MyApi/*.csproj src/MyApi/
RUN dotnet restore

COPY . .

EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080
ENV DOTNET_USE_POLLING_FILE_WATCHER=1

ENTRYPOINT ["dotnet", "watch", "run", "--project", "src/MyApi/MyApi.csproj"]

# ============ Production ============
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS production
WORKDIR /app

RUN addgroup --system --gid 1001 appgroup \
    && adduser --system --uid 1001 appuser --ingroup appgroup

COPY --from=build /app/publish .

USER appuser

EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080

ENTRYPOINT ["dotnet", "MyApi.dll"]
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
      - .:/src
    environment:
      - ConnectionStrings__Default=Host=db;Database=appdb;Username=app;Password=app
      - DownstreamApi__BaseUrl=http://wiremock:8080
      - Logging__LogLevel__Default=Debug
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
	$(DOCKER_COMPOSE) run --rm api dotnet restore

# === Development ===

run:
	$(DOCKER_COMPOSE) up

run-deps:
	$(DOCKER_COMPOSE) up -d db wiremock

stop:
	$(DOCKER_COMPOSE) down

clean:
	$(DOCKER_COMPOSE) down -v --remove-orphans
	rm -rf src/*/bin src/*/obj tests/*/bin tests/*/obj

# === Code Quality ===

lint:
	$(DOCKER_COMPOSE) run --rm api dotnet build --no-restore -warnaserror
	$(MAKE) spec-lint

fmt:
	$(DOCKER_COMPOSE) run --rm api dotnet format

fmt-check:
	$(DOCKER_COMPOSE) run --rm api dotnet format --verify-no-changes

# === Testing ===

test:
	$(DOCKER_COMPOSE) run --rm api dotnet test tests/MyApi.Tests.Unit --no-restore -v normal

test-bdd:
	$(DOCKER_COMPOSE) run --rm api dotnet test tests/MyApi.Tests.BDD --no-restore -v normal

test-contract:
	$(DOCKER_COMPOSE) run --rm api dotnet test tests/MyApi.Tests.Contract --no-restore -v normal

test-int:
	$(DOCKER_COMPOSE) run --rm api dotnet test tests/MyApi.Tests.Integration --no-restore -v normal

test-all:
	$(DOCKER_COMPOSE) run --rm api dotnet test --no-restore -v normal

# === Build ===

build:
	$(DOCKER_COMPOSE) run --rm api dotnet build -c Release --no-restore

docker-build:
	docker build -t my-api:latest -f docker/Dockerfile --target production .

publish:
	$(DOCKER_COMPOSE) run --rm api dotnet publish src/MyApi/MyApi.csproj -c Release -o /app/publish

# === API Specification ===

spec-lint:
	docker run --rm -v $$(pwd)/api:/api stoplight/spectral lint /api/openapi.yaml

spec-gen:
	$(DOCKER_COMPOSE) run --rm api dotnet tool run nswag run nswag.json

spec-docs:
	docker run --rm -v $$(pwd)/api:/api -v $$(pwd)/docs:/docs redocly/cli build-docs /api/openapi.yaml -o /docs/index.html
```

---

## 9. Project Files

**MyApi.csproj:**
```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="FluentValidation" Version="11.9.0" />
    <PackageReference Include="FluentValidation.DependencyInjectionExtensions" Version="11.9.0" />
    <PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="8.0.0" />
    <PackageReference Include="Swashbuckle.AspNetCore" Version="6.5.0" />
  </ItemGroup>

</Project>
```

**MyApi.Tests.Unit.csproj:**
```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <IsPackable>false</IsPackable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="FluentAssertions" Version="6.12.0" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.9.0" />
    <PackageReference Include="Moq" Version="4.20.70" />
    <PackageReference Include="xunit" Version="2.7.0" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.5.7" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\..\src\MyApi\MyApi.csproj" />
  </ItemGroup>

</Project>
```

**MyApi.Tests.BDD.csproj:**
```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <IsPackable>false</IsPackable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="FluentAssertions" Version="6.12.0" />
    <PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" Version="8.0.0" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.9.0" />
    <PackageReference Include="SpecFlow.xUnit" Version="3.9.74" />
    <PackageReference Include="xunit" Version="2.7.0" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.5.7" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\..\src\MyApi\MyApi.csproj" />
  </ItemGroup>

</Project>
```

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | YYYY-MM-DD | [Author] | Initial release |
