# ERP Backend (.NET 10 Web API)

Backend API scaffold for the ERP suite.

## Setup

```bash
dotnet restore .\src\ERP.Api\ERP.Api.csproj
```

## Run

```bash
dotnet run --project .\src\ERP.Api\ERP.Api.csproj
```

## Available starter endpoints

- `GET /api/ping`
- `GET /health`
- OpenAPI in development: `/openapi/v1.json`

## ERP module placeholders

- `src/ERP.Api/Modules/ProductManufacturing/`
- `src/ERP.Api/Modules/FinanceCOA/`
