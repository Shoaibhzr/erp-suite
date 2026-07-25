# ERP Suite Monorepo

This repository hosts a split small-business ERP architecture:

- **`frontend/`**: Angular application for the ERP user interface
- **`backend/`**: .NET 10 Web API for ERP domain services and integrations

## Structure

```text
.
├─ frontend/
│  └─ src/app/modules/
│     ├─ product-manufacturing/
│     └─ finance-coa/
└─ backend/
   └─ src/ERP.Api/Modules/
      ├─ ProductManufacturing/
      └─ FinanceCOA/
```

## Prerequisites

- Node.js 20+ and npm
- .NET SDK 10.0+

## Setup

1. Install frontend dependencies:
   `cd frontend && npm install`
2. Restore backend dependencies:
   `cd backend && dotnet restore .\src\ERP.Api\ERP.Api.csproj`

## Run

1. Frontend (Angular dev server):
   `cd frontend && npm start`
2. Backend (.NET Web API):
   `cd backend && dotnet run --project .\src\ERP.Api\ERP.Api.csproj`

Default endpoints:

- Frontend: `http://localhost:4200`
- Backend OpenAPI (development): `http://localhost:5000/openapi/v1.json` or `https://localhost:5001/openapi/v1.json`
- Backend health check: `/health`

## ERP Domain Placeholders

Initial module placeholders are present in both frontend and backend for:

- Product + Manufacturing
- Finance / Chart of Accounts (COA)
