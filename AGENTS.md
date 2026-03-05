# AGENTS.md

This file defines how coding agents should operate in this repository.

## Repository snapshot

- Solution: `BackTask.sln`
- API project: `BackTask/BackTask.csproj`
- Stack: ASP.NET Core Web API (`netcoreapp3.1`), Entity Framework Core (SQL Server), AutoMapper, Swagger
- Main layers:
  - Controllers: `BackTask/Controllers`
  - DTOs: `BackTask/Dto`
  - Repository interfaces: `BackTask/Interface`
  - Repository implementations: `BackTask/Implementation`
  - EF Core context + entities: `BackTask/Database`
  - Migrations: `BackTask/Migrations`

## Primary goal

Preserve and improve the CRUD API behavior for:

- Country
- City
- Customer

while keeping controller/repository/DTO mapping consistent with the existing architecture.

## Local setup and verification

Run from repository root:

```bash
dotnet restore BackTask.sln
dotnet build BackTask.sln
```

Run the API:

```bash
dotnet run --project BackTask/BackTask.csproj
```

Swagger UI is enabled in Development and typically available at:

- `http://localhost:<port>/swagger`

## Database notes

- Connection string is configured in `BackTask/appsettings.json` under `ConnectionStrings:DefaultConnection`.
- This app expects SQL Server.
- If schema changes are introduced, update EF migrations in `BackTask/Migrations`.

Common migration flow (only when entity schema actually changes):

```bash
dotnet ef migrations add <DescriptiveName> --project BackTask/BackTask.csproj
dotnet ef database update --project BackTask/BackTask.csproj
```

## Coding conventions for agents

- Keep existing layering:
  - HTTP concerns in Controllers.
  - Data access in `Implementation/*Repository.cs`.
  - Contracts in `Interface/*Repository.cs`.
  - Mapping in `Mapping/MappingProfile.cs` and DTOs.
- Favor async repository and controller methods (match current style).
- Keep route patterns and response semantics backward compatible unless explicitly asked to change them.
- Avoid broad refactors unless required for the task.
- Do not introduce new dependencies unless needed for the requested change.

## Safety and secrets

- Do not commit real credentials or rotate existing connection string values in tracked files unless the task explicitly requires it.
- Prefer environment-specific overrides for local secrets.

## Change checklist

Before finishing a task:

1. Build succeeds (`dotnet build BackTask.sln`).
2. Any updated endpoints compile and follow existing DTO/repository flow.
3. If entities changed, migrations are included.
4. No unrelated files are modified.

