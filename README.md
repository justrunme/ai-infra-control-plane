# AI Infrastructure Control Plane

Governed private AI control plane on Kubernetes.

[![Animated preview of the AI Infrastructure Control Plane](docs/videos/previews/hero-overview.gif)](docs/videos/previews/hero-overview.gif)

[![CI](https://github.com/justrunme/ai-infra-control-plane/actions/workflows/ci.yml/badge.svg)](https://github.com/justrunme/ai-infra-control-plane/actions/workflows/ci.yml)
[![Release](https://github.com/justrunme/ai-infra-control-plane/actions/workflows/release.yml/badge.svg)](https://github.com/justrunme/ai-infra-control-plane/actions/workflows/release.yml)
![License](https://img.shields.io/badge/license-MIT-green)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-control%20API-009688)
![Kubernetes](https://img.shields.io/badge/Kubernetes-platform%20engineering-326CE5)
![Terraform](https://img.shields.io/badge/Terraform-infrastructure-844FBA)
![Trivy](https://img.shields.io/badge/Trivy-security%20scan-1904DA)
[![Case study](https://img.shields.io/badge/case-justrunme.com-111111)](https://justrunme.com/cases/ai-infra-control-plane/)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/justrunme/ai-infra-control-plane/badge)](https://securityscorecards.dev/viewer/?uri=github.com/justrunme/ai-infra-control-plane)

Evidence: [docs/EVIDENCE.md](docs/EVIDENCE.md)

Case study: [AI Infra Control Plane](https://justrunme.com/cases/ai-infra-control-plane/) · [Andrey Lesnikov](https://justrunme.com/)

## What it does

- Evaluates governance decisions (`/governance/evaluate`) with durable approvals and tenant isolation
- Emits GitOps-oriented remediation proposals and verifies runtime enforcement contracts
- Ships a control API with an operator dashboard (status, inventory drift, governance playground)

## Why

- Private inference needs an explicit Detect → Decide → Approve → Verify loop, not ad-hoc gateway rules
- Control plane concerns (policy, quotas, approvals) stay separate from the execution plane ([AI Runtime Platform](https://github.com/justrunme/ai-runtime-platform))

## Quickstart

```bash
make platform-demo && make platform-demo-verify
```

## Architecture

```mermaid
flowchart LR
  Client[Client / operator] --> API[apps/control-api]
  API --> Gov[governance evaluate / approve]
  Gov --> PG[(Postgres / SQLite)]
  API --> Helm[infra/helm + CRDs]
  Helm --> Argo[infra/argocd]
  Argo --> RT[AI Runtime Platform]
  CI[.github/workflows/ci.yml] --> API
  CI --> Rel[.github/workflows/release.yml]
```

## On justrunme.com

This repository is the public evidence base for:

| Case | URL |
| --- | --- |
| **AI Infra Control Plane** (primary) | https://justrunme.com/cases/ai-infra-control-plane/ |
| RAG Knowledge Platform | https://justrunme.com/cases/rag-knowledge-platform/ |
| Cost and Token Observability | https://justrunme.com/cases/cost-token-observability/ |

Site: [justrunme.com](https://justrunme.com/) · Author: [Andrey Lesnikov](https://justrunme.com/about/)

```text
Detect → Decide → Approve → GitOps Proposal → Verify
```

| Tier | What you get |
| --- | --- |
| **Supported** | `/governance/evaluate`, durable decisions/approvals (Postgres HA / SQLite single-node), tenant isolation + JWT-only tenant, RBAC roles, quota `onUnavailable`, signed OCI Helm/images, capability contracts registry, durable PolicyBundle generations + OCI load/signature verify, optional GitHub draft-PR provider, runtime verification contract, capability-bound approvals |
| **Reference** | Argo sync status verified in kind e2e, CRDs without in-tree controller, live Redis/Prometheus demo integrations |
| **Experimental** | Forecasting sims, FinOps CSV helpers, intent heuristics |

Current release line: **v2.5.0**.  
Recommended pair: **Control Plane v2.5.x + Runtime v2.4.x**  
([Runtime compatibility matrix](https://github.com/justrunme/ai-runtime-platform/blob/main/docs/compatibility-matrix.md)).  
Upgrade: [v1 → v2.0](docs/upgrade-v1-to-v2.0.md) · maturity: [maturity-boundary.md](docs/maturity-boundary.md).

### Run in 2 minutes

```sh
make platform-demo && make platform-demo-verify
# production overlay: Redis + Prometheus
make platform-demo-production && make platform-demo-production-verify
# enterprise overlay: + Keycloak OIDC
make platform-demo-enterprise && make platform-demo-enterprise-verify
```

Golden path:

```text
request → versioned PolicyBundle evaluate → decision_id
       → allow | block | approval_required (+ approval_id)
       → human approve/reject → retry with x-ai-approval-id → allow
```

Docs: [durable governance](docs/durable-governance.md) · [remediation](docs/remediation-proposals.md) · [RBAC](docs/rbac.md) · [capability contracts](docs/capability-contracts.md) · [roadmap](docs/product-roadmap.md) · [architecture](docs/platform-architecture.md) · [demo](demo/platform/README.md)

## Operator Dashboard

The control API serves a live operator dashboard at `/` with platform status,
topology health, model inventory, a **governance playground**, and **inventory
drift detection**, refreshed every few seconds.

![AI Infrastructure Control Plane operator dashboard](docs/images/operator-dashboard.png)

### Governance Playground

> **Interactive demo** | Click the animated preview to watch the governance playground and drift detection walkthrough.

[![Animated preview of the governance playground and inventory drift](docs/videos/previews/governance-playground.gif)](https://github.com/justrunme/ai-infra-control-plane/releases/download/v2.4.0/governance-playground.mp4)

Submit an AI platform request through the live governance pipeline without leaving the browser:

- `POST /governance/evaluate` — returns `decision_id`, `policy_bundle_id`, and `approval_id` when needed
- `GET/POST /approvals/*` — durable human approval lifecycle
- Presets on `/` for low-risk dev, production external, and budget-exceeded scenarios

### Inventory Drift Detection

Compare configured model inventory (`MODEL_INVENTORY_PATH` / Helm ConfigMap) against live Ollama and vLLM probes:

- `GET /drift` — desired vs actual models per backend, missing/unexpected lists
- Prometheus gauges: `ai_control_inventory_in_sync`, `ai_control_inventory_drift`

## How the Projects Fit Together

This repository is the **Control Plane** of the [AI Infrastructure OS](docs/product-roadmap.md). The **Execution Plane** lives in [ai-runtime-platform](https://github.com/justrunme/ai-runtime-platform).

| Layer | Role in AI Infrastructure OS | Repository |
| --- | --- | --- |
| **Execution Plane** | Runs inference, routes traffic, enforces governance verdicts | [justrunme/ai-runtime-platform](https://github.com/justrunme/ai-runtime-platform) |
| **Control Plane** | Policy, cost, topology, drift, SLO, fleet operations | [justrunme/ai-infra-control-plane](https://github.com/justrunme/ai-infra-control-plane) |

The Execution Plane runs workloads. The Control Plane evaluates policy and the runtime enforces verdicts at the inference boundary via `CONTROL_PLANE_URL`.

## Product Walkthroughs

### Governance Decision Flow

[![Animated preview of the AI governance decision flow](docs/videos/previews/governance-pipeline.gif)](https://github.com/justrunme/ai-infra-control-plane/releases/download/v2.4.0/governance-pipeline.mp4)

### AI Infrastructure Digital Twin

[![Animated preview of the AI infrastructure digital twin](docs/videos/previews/digital-twin.gif)](https://github.com/justrunme/ai-infra-control-plane/releases/download/v2.4.0/digital-twin.mp4)

### Forecast-driven Scaling

[![Animated preview of forecast-driven scaling](docs/videos/previews/forecast-driven-scaling.gif)](https://github.com/justrunme/ai-infra-control-plane/releases/download/v2.4.0/forecast-driven-scaling.mp4)

## Architecture (short)

Control Plane decides; Execution Plane enforces. Detailed diagrams live in [`docs/platform-architecture.md`](docs/platform-architecture.md).

```text
Client → Runtime gateway → POST /governance/evaluate → verdict
                              ↑ PolicyBundle + durable decision store
```

## Scope

- **Production path:** governed evaluate with `decision_id` / `policy_bundle_id`, durable approvals, probes, drift, Helm, CI supply chain.
- **Integrated demo:** Redis quota, Prometheus inputs, Keycloak OIDC, gateway enforcement.
- **Prototype / reference:** TimesFM forecasting, FinOps CSV heuristics, static multi-cluster fleet, OTel sample emitter.

## Repository Layout

```text
apps/
  control-api/        FastAPI service with health and model status endpoints
infra/
  helm/               Kubernetes packaging
  terraform/          Cloud bootstrap modules
    k3s-bootstrap/    Example Hetzner VM bootstrap with cloud-init and k3s
observability/
  grafana/            Dashboards and metrics notes
  loki/               Loki and Promtail logging examples
  otel-genai/         OpenTelemetry GenAI telemetry reference implementation
forecasting/
  timesfm/            Experimental capacity forecasting module
experiments/
  inference-autoscaling/ Forecast-driven inference scaling recommendations
governance/
  agents/             Agent-to-model/tool/policy bindings
  cost/               AI cost governance policy engine
  intent/             Natural-language intent to governed execution plan
  policy-packs/       Environment and team-specific policy overlays
  prompt-security/    PII, secret, and prompt-injection checks
  quota/              Tenant quota policy checks
  registry/           Signed model registry and attestation metadata
  risk/               AI request risk scoring engine
  approval/           Human approval workflow reference implementation
  pipeline/           End-to-end AI governance decision pipeline
  tools/              MCP tool registry and action allowlists
security/
  trivy/              Container and IaC scan configuration
  opa/                Kubernetes policy gates for rendered manifests
docs/
  architecture.md     System design notes
  case-study.md       Case study and demo flow
  digital-twin.md     AI infrastructure topology model
  platform-architecture.md Technical platform architecture
```

## Local Development

```sh
cd apps/control-api
python3.12 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Run tests:

```sh
make venv
make test
```

The project targets Python 3.12 for local development and CI.

Run the platform demo:

```sh
make demo
```

The demo prints the key control API endpoints and runs the end-to-end governance pipeline from `governance/pipeline/sample_requests.csv`.

## Control API

The control API exposes operator-facing signals for private AI infrastructure:

- `GET /` - live operator dashboard with governance playground and drift panel (HTML).
- `GET /livez` - process liveness (no store dependency).
- `GET /readyz` - readiness (decision store ping + policy bundle).
- `GET /health` - operator-facing status (`ok` / `degraded` with store flags).
- `GET /healthz` - liveness alias for older probes and demos.
- `GET /models` - configured model backends and status.
- `GET /metrics` - Prometheus-compatible text metrics.
- `GET /capacity` - aggregate model serving capacity.
- `GET /cost` - estimated hourly, daily, and monthly cost.
- `GET /summary` - compact status for dashboards and demos.
- `GET /governance/inputs/status` - Redis quota and Prometheus input status.
- `POST /intent/resolve` - intent-to-agent/model/tool/region execution planning.
- `POST /governance/evaluate-tool` - governed MCP tool call decision.
- `POST /governance/evaluate-response` - post-response quality, latency, and cost evaluation.

### Model Inventory

The model inventory is configuration-driven. By default the API loads
`app/model_inventory.json` shipped with the image, but you can point it at any
JSON file:

```sh
export MODEL_INVENTORY_PATH=/etc/ai-control-plane/model_inventory.json
```

The file is a JSON array of model entries; see
`apps/control-api/examples/model_inventory.sample.json` for a multi-backend
example. If the file is missing or malformed, the API falls back to a built-in
inventory so the control plane stays observable.

### Ollama Backend Probe

Set `OLLAMA_BASE_URL` to point the control API at an Ollama backend:

```sh
export OLLAMA_BASE_URL=http://localhost:11434
```

The API exposes:

- `GET /backends/ollama/health` - backend reachability and status.
- `GET /backends/ollama/models` - model names returned by Ollama `/api/tags`.
- `GET /backends/ollama/latency` - lightweight latency measurement for `/api/tags`.

### vLLM Backend Probe

Set `VLLM_BASE_URL` to point the control API at a vLLM OpenAI-compatible server:

```sh
export VLLM_BASE_URL=http://localhost:8000
```

The API exposes:

- `GET /backends/vllm/health` - backend reachability and status.
- `GET /backends/vllm/models` - model ids returned by vLLM `/v1/models`.
- `GET /backends/vllm/latency` - lightweight latency measurement for `/v1/models`.

### Prometheus Metrics

`GET /metrics` exposes Prometheus-compatible metrics for request traffic, backend health, model inventory, capacity, and estimated cost.

Core metrics:

- `ai_control_http_requests_total`
- `ai_control_http_request_latency_ms`
- `ai_control_backend_up`
- `ai_control_backend_latency_ms`
- `ai_control_model_available`
- `ai_control_capacity_available`
- `ai_control_estimated_hourly_cost_usd`

### AI Infrastructure Digital Twin

`GET /topology` exposes a live platform graph for private AI infrastructure components, dependencies, health, telemetry, and operational signals. The Ollama and vLLM nodes reflect live backend probe results (healthy/degraded plus measured latency). See `docs/digital-twin.md`.

`GET /drift` compares configured model inventory against live Ollama and vLLM probes and reports missing or unexpected models per backend.

`POST /governance/evaluate` runs a single AI request through workload identity, policy packs, prompt security, tenant quota, model registry, cost, risk, approval, sovereign AI, and live telemetry checks, then returns the final verdict for the operator dashboard playground and runtime enforcement path.

### AI Cost Governance

`governance/cost` evaluates model usage, team budgets, token spend, and forecasted monthly cost into `allow`, `warn`, or `block` decisions.

### AI Approval Workflow

`governance/approval` evaluates high-risk AI platform requests into `allow`, `approval_required`, or `block` decisions for human approval gates.

### AI Governance Layer

`governance/cost`, `governance/risk`, and `governance/approval` model cost control, risk scoring, and human approval gates for private AI infrastructure.

`governance/pipeline` connects those signals into an end-to-end decision flow: request telemetry, cost decision, risk score, approval decision, and final verdict.

Run the demo pipeline:

```sh
python3.12 governance/pipeline/run_pipeline.py \
  --requests governance/pipeline/sample_requests.csv
```

## Container Images

Every merge to `main` builds and pushes the control API image to GitHub Container Registry:

```text
ghcr.io/justrunme/ai-infra-control-plane:latest
ghcr.io/justrunme/ai-infra-control-plane:<git-sha>
```

Images are signed with cosign and accompanied by an SPDX SBOM artifact from the release workflow. Tag releases with `v*` (for example `v1.0.0`) to publish semver tags. Current release line: **v2.5.0**.

## Kubernetes Deployment

From the published OCI chart (preferred):

```sh
helm upgrade --install ai-control-plane \
  oci://ghcr.io/justrunme/charts/ai-control-plane \
  --version 2.5.0 \
  --set image.repository=ghcr.io/justrunme/ai-infra-control-plane \
  --set image.tag=2.5.0
```

Or from a git checkout:

```sh
helm upgrade --install ai-control-plane infra/helm/ai-control-plane \
  --set image.repository=ghcr.io/justrunme/ai-infra-control-plane \
  --set image.tag=2.5.0
```

The chart ships security-hardened single-node defaults. Use `values-production.yaml` for PostgreSQL HA, HPA, PDB, JWT fail-closed, NetworkPolicy and monitoring resources. See `infra/helm/ai-control-plane/README.md`.

## Documentation

- `docs/case-study.md` explains the problem, architecture, capabilities, governance pipeline, observability, forecasting, GitOps, security, and demo flow.
- `docs/platform-architecture.md` describes the system boundary, logical layers, control API, governance architecture, delivery path, and extension points.

## Project status

The v2.5 control-plane contract is feature-complete for the declared
Supported scope. Pair with [AI Runtime Platform](https://github.com/justrunme/ai-runtime-platform)
**v2.4.x** for the closed loop. Further work is maintenance-oriented:
compatibility testing, security updates, dependency upgrades and external
deployment evidence.

Honest limitations and deferred items: [`docs/maturity-boundary.md`](docs/maturity-boundary.md),
[`docs/backlog.md`](docs/backlog.md).

```sh
bash demo/e2e/kind-e2e.sh   # Helm on kind: allow/block/approval + PVC restart
```

## Author

Andrey Lesnikov — Senior DevOps & AI Platform Engineer  
[https://orcid.org/0009-0004-7583-4314](https://orcid.org/0009-0004-7583-4314)
