**English** | [Tiếng Việt](README-vi.md)

# .NET 10 Clean Architecture & Zero Trust Authorization

A reference Web API template on **.NET 10** demonstrating **Clean Architecture**, **CQRS with MediatR**, **Domain-Driven Design**, and a **Zero Trust multi-layer authorization** pipeline — built to show how a scalable, testable codebase keeps business logic completely separate from infrastructure (database, UI, security).

<!-- TODO: add demo screenshot here (Scalar/Swagger API docs + a sample authorized request) -->

## Features

- **Clean Architecture** — four physical projects, dependencies only point inwards
- **CQRS** — commands/queries via MediatR, DTOs as records, FluentValidation on input
- **Zero Trust authorization (4 layers)** on protected endpoints:
  1. **Scope check** — the client app must hold the API scope (e.g. `news.write`)
  2. **PBAC check** — role from JWT is resolved against the database for the required permission (e.g. `articles:create`), avoiding JWT bloat
  3. **ABAC check** — dynamic attribute conditions (e.g. `department == "News"`)
  4. **Audit logging** — every allow/deny decision is persisted
- **Identity & JWT** — ASP.NET Core Identity with role/permission management (`/api/roles`, `/api/users`); lean JWTs carrying only UserId, Role, Scope and Department, with permissions resolved server-side
- **EF Core + PostgreSQL** persistence in the Infrastructure layer
- **API docs** via Scalar/Swagger
- **Unit tests** for the Application layer (`DemoC#.Application.Tests`)

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | .NET 10, ASP.NET Core Web API |
| Application | MediatR (CQRS), FluentValidation |
| Persistence | EF Core, PostgreSQL |
| Auth | ASP.NET Core Identity, JWT |
| Docs | Scalar / Swagger |

## Architecture

```
DemoC# (Presentation)        Controllers, API docs
   │
DemoC#.Infrastructure        EF Core, Identity, JWT, Zero Trust handlers
   │
DemoC#.Application           CQRS handlers, DTOs, validation
   │
DemoC#.Domain                Entities — zero external dependencies
```

Deep-dives on the JWT design and session/token security live in [`docs/`](docs/).

## Getting Started

Prerequisites: .NET 10 SDK and a PostgreSQL instance.

```bash
git clone https://github.com/thang1834/DemoCsharp-CleanArchitecture.git
cd DemoCsharp-CleanArchitecture
# set your PostgreSQL connection string in the API project's appsettings
dotnet run --project DemoC#
```

Then open the Scalar/Swagger UI, register/login via `/api/auth/login` to get a JWT, and call a protected endpoint to watch the four Zero Trust layers evaluate (and audit) the request.

```bash
dotnet test   # Application-layer unit tests
```

## License
[](url)

MITNC-1.0 (source-available, not OSI-approved; earlier releases keep old license) - see LICENSE.
