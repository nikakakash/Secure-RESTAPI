# DotnetAPI — Secure RESTful API with JWT

A secure RESTful API built with **ASP.NET Core 9**, demonstrating JWT-based
authentication, PBKDF2 password hashing, and parameterised data access with
Dapper and SQL Server stored procedures. Developed as a bachelor project
(Caucasus University, BPRO 4242).

> 📄 **Full technical documentation (Georgian):** [`docs/ტექნიკური_დოკუმენტაცია.docx`](docs/%E1%83%A2%E1%83%94%E1%83%A5%E1%83%9C%E1%83%98%E1%83%99%E1%83%A3%E1%83%A0%E1%83%98_%E1%83%93%E1%83%9D%E1%83%99%E1%83%A3%E1%83%9B%E1%83%94%E1%83%9C%E1%83%A2%E1%83%90%E1%83%AA%E1%83%98%E1%83%90.docx)
> — architecture, UML diagrams, full API reference, install guide and user manual.

## Features

- **JWT authentication** — register, login, token refresh; tokens signed with HMAC-SHA512.
- **Secure password storage** — PBKDF2 (HMAC-SHA256, 100 000 iterations) with a unique
  128-bit random salt per user plus a server-side pepper.
- **User management** — list, upsert and delete users (CRUD).
- **Post management** — create, read (filter + search), update and delete posts;
  users manage only their own posts via the JWT `UserId` claim.
- **Interactive API docs** — Swagger / OpenAPI with built-in Bearer authorization.
- **Automated tests & CI** — xUnit integration tests and a GitHub Actions pipeline.

## Architecture

A layered architecture: **Controllers → Helpers (services) → Data access (Dapper) →
SQL Server (stored procedures)**.

| Layer | Components |
|-------|-----------|
| Presentation | `AuthController`, `UserCompleteController`, `PostController` |
| Services / Helpers | `AuthHelpers` (hashing, JWT), `ReusableSQL` |
| Data access | `DataContextDapper` |
| Database | `TutorialAppSchema` — tables `Users`, `Auth`, `Posts` + `sp*` procedures |

## Tech Stack

- **.NET 9** / C# — ASP.NET Core Web API (Kestrel)
- **Dapper** 2.1.66 — data access via stored procedures
- **Microsoft.Data.SqlClient** 6.1.3 — SQL Server connectivity
- **Microsoft.AspNetCore.Authentication.JwtBearer** 9.0.0 — JWT
- **AutoMapper** 12.0.1 — DTO ↔ model mapping
- **Swashbuckle.AspNetCore** 6.9.0 — Swagger / OpenAPI
- **xUnit** + **FluentAssertions** — testing

## API Endpoints

| Method | Route | Access | Description |
|--------|-------|--------|-------------|
| POST | `/Auth/Register` | Public | Register a new user |
| POST | `/Auth/Login` | Public | Authenticate, returns a JWT |
| GET | `/Auth/RefreshToken` | Bearer | Issue a new token |
| PUT | `/Auth/ResetPassword` | Bearer | Change password |
| GET | `/UserComplete/GetUsers/{userId}/{isActive}` | Bearer | List users |
| PUT | `/UserComplete/UpsertUser` | Bearer | Create/update a user |
| DELETE | `/UserComplete/DeleteUser/{userId}` | Bearer | Delete a user |
| GET | `/Post/Posts/{postId}/{userId}/{searchText}` | Bearer | List posts (filters) |
| GET | `/Post/MyPosts` | Bearer | Current user's posts |
| PUT | `/Post/UpsertPost` | Bearer | Create/update a post |
| DELETE | `/Post/Post/{postId}` | Bearer | Delete own post |

## Getting Started

### Prerequisites

- [.NET SDK 9.0+](https://dotnet.microsoft.com/download)
- Microsoft SQL Server (or Express / LocalDB)
- An IDE: Visual Studio 2022, VS Code or Rider

### Installation

```bash
git clone https://github.com/nikakakash/DotnetAPI.git
cd DotnetAPI
dotnet restore
```

1. Create the database and the `TutorialAppSchema` schema with its tables and
   stored procedures.
2. Configure `appsettings.json` — set `ConnectionStrings:DefaultConnection`,
   `ApiSettings:TokenKey` and `ApiSettings:PasswordKey`.
3. Run the API:

```bash
dotnet run
```

4. Open Swagger at <http://localhost:5000/swagger>.

> ⚠️ **Security note:** `TokenKey` and `PasswordKey` should **not** be committed to
> the repository in production. Use `dotnet user-secrets`, environment variables
> or a secret manager / key vault.

## Testing

Integration tests (require a running server + database):

```bash
dotnet test
```

## Continuous Integration

GitHub Actions ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs on every
push and pull request to `main`: `dotnet restore` → `dotnet build` (Release).

## Project Structure

```
DotnetAPI/
├── Controllers/      # AuthController, UserCompleteController, PostController
├── Helpers/          # AuthHelpers (PBKDF2, JWT), ReusableSQL
├── Data/             # DataContextDapper, repositories
├── Dtos/             # Data Transfer Objects
├── Models/           # Domain models (UserComplete, Post, ...)
├── DotnetAPI.Tests/  # xUnit integration tests
├── docs/             # Technical documentation + diagrams
└── Program.cs        # App startup, JWT, CORS, Swagger
```

## Authors

- Nika Kakashvili
- Giorgi Tsnobiladze

Bachelor project — Caucasus University, Computer Science (BPRO 4242).
