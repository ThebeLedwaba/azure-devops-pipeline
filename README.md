# Azure DevOps Pipeline (FastAPI + Docker + Terraform + GitHub Actions)

A compact, end-to-end cloud infrastructure and CI/CD reference repository that tests a containerized **FastAPI** telemetry service, provisions **Azure** infrastructure with **Terraform** (ACR + Linux App Service Plan + Web App for Containers), and includes a manual **teardown workflow** to avoid ongoing cloud costs.

## Architecture

```text
Push to main                       Manual trigger (workflow_dispatch)
     │                                             │
     ▼                                             ▼
┌────────────────────────────────┐   ┌────────────────────────────────┐
│ .github/workflows/deploy.yml   │   │ .github/workflows/destroy.yml  │
│  1. Checkout & Python 3.10     │   │  1. Checkout                   │
│  2. pip install + pytest app/  │   │  2. Azure Login (secret)       │
│  3. Azure Login (secret)       │   │  3. Terraform Init & Destroy   │
│  4. Terraform Init & Apply     │   └────────────────────────────────┘
└───────────────┬────────────────┘
                │ provisions
                ▼
┌─────────────────────────────────────────────────────────────────────┐
│ Resource Group: rg-devops-pipeline-prod (Central India)             │
│  ├── Azure Container Registry: acrdevopspipelinesa (Basic)          │
│  ├── App Service Plan: asp-devops-pipeline (Linux, B1)              │
│  └── Linux Web App: app-telemetry-devops-api (port 8000)            │
│       └── Pulls: <acr-login-server>/telemetry-api:latest            │
└─────────────────────────────────────────────────────────────────────┘
```

## Repository Structure

```text
azure-devops-pipeline/
├── .github/workflows/
│   ├── deploy.yml              # CI test + Terraform apply on push to main
│   └── destroy.yml             # Manual Terraform destroy (workflow_dispatch)
├── app/
│   ├── main.py                 # FastAPI service (/ and /health endpoints)
│   ├── test_main.py            # pytest unit tests via TestClient
│   └── requirements.txt        # Pinned Python dependencies
├── terraform/
│   ├── main.tf                 # RG, ACR, App Service Plan (B1), Linux Web App
│   ├── variables.tf            # location, resource_group_name, app_name
│   ├── outputs.tf              # ACR login server & public Web App URL
│   └── .terraform.lock.hcl     # Locked azurerm ~> 3.0 provider
└── Dockerfile                  # Multi-stage python:3.11-slim container build
```

## API Endpoints (`app/main.py`)

| Method | Endpoint | Response | Description |
|--------|----------|----------|-------------|
| `GET` | `/` | `200 OK` | Returns `{ "status": "healthy", "environment": "...", "service": "telemetry-api" }` (`ENVIRONMENT` defaults to `"production"`). |
| `GET` | `/health` | `200 OK` | Returns `{ "status": "UP", "checks": { "database": "connected", "storage": "ready" } }`. |

## Terraform Configuration

### Resources (`terraform/main.tf`)
- `azurerm_resource_group.rg` — Resource group (`var.resource_group_name`, default `rg-devops-pipeline-prod`)
- `azurerm_container_registry.acr` — Basic ACR (`acrdevopspipelinesa`, `admin_enabled = true`)
- `azurerm_service_plan.app_plan` — Linux App Service Plan (`asp-devops-pipeline`, SKU `B1`)
- `azurerm_linux_web_app.app` — Linux Web App for Containers (`var.app_name`, default `app-telemetry-devops-api`, `WEBSITES_PORT=8000`, `always_on = true`)

### Variables (`terraform/variables.tf`)

| Variable | Default | Description |
|----------|---------|-------------|
| `location` | `Central India` | Primary Azure region for resources |
| `resource_group_name` | `rg-devops-pipeline-prod` | Azure Resource Group name |
| `app_name` | `app-telemetry-devops-api` | Globally unique Linux Web App name |

### Outputs (`terraform/outputs.tf`)
- `azure_container_registry_server` — ACR login server endpoint
- `web_app_url` — Public HTTPS URL for the deployed Web App

## Local Development

### Run tests
```bash
pip install -r app/requirements.txt
PYTHONPATH=. pytest app/
```

### Run locally with Uvicorn
```bash
uvicorn app.main:app --reload --port 8000
```

### Build and run with Docker
```bash
docker build -t telemetry-api:latest .
docker run --rm -p 8000:8000 -e ENVIRONMENT=local telemetry-api:latest
```

Verify both endpoints:
```bash
curl http://localhost:8000/
curl http://localhost:8000/health
```

### Validate Terraform locally
```bash
cd terraform
terraform init -backend=false
terraform validate
```

## CI/CD Setup (GitHub Actions)

1. Create an Azure Service Principal with permission to manage the target subscription/resource group and store the JSON output as a GitHub repository secret named `AZURE_CREDENTIALS`.
2. Push to `main` to run [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml) (runs `pytest app/`, logs into Azure, and executes `terraform apply -auto-approve`).
3. To tear down resources and conserve quota/credits, run [`.github/workflows/destroy.yml`](./.github/workflows/destroy.yml) manually from the **Actions** tab (`workflow_dispatch`).

## Known Limitations & Production Hardening

- **Remote Terraform state**: `terraform/main.tf` currently uses local state. Add an `azurerm` backend (Azure Storage container) so `deploy.yml` and `destroy.yml` share state across ephemeral GitHub Actions runners.
- **Image build & push stage**: `deploy.yml` currently runs tests and `terraform apply`, but does not yet build and push `telemetry-api:latest` to ACR; add a `docker build` + `docker push` (or `az acr build`) job to complete full app delivery.
- **Identity & secrets**: Replace ACR admin credentials (`admin_enabled = true`) with a Web App Managed Identity (`AcrPull` role) and consider GitHub OIDC federated credentials instead of long-lived `AZURE_CREDENTIALS` secrets.
- **Real health checks**: `/health` currently returns static check payloads; wire it to real downstream checks once a database or storage dependency is added.
- **Hardcoded global names**: `acrdevopspipelinesa` and `asp-devops-pipeline` are fixed in `main.tf` — parameterize them via `variables.tf` for multi-environment reuse.
