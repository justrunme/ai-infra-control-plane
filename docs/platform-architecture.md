# Platform Architecture

## System Boundary

AI Infrastructure Control Plane operates the platform layer around private AI workloads. It does not implement prompt orchestration, agent memory, or multi-agent workflows. Its responsibility is infrastructure operation:

- deploy model-facing services;
- observe health, latency, capacity, logs, and cost;
- forecast capacity pressure;
- apply GitOps and security controls;
- evaluate governance decisions before high-risk AI operations.

## Platform Reference Architecture

```mermaid
flowchart TB
    User["AI Consumer"]
    API["Control API<br/>FastAPI"]

    subgraph ControlPlane["AI Infrastructure Control Plane"]
        Capacity["Capacity Planner"]
        Cost["Cost Governance"]
        Risk["Risk Scoring"]
        Approval["Approval Engine"]
        Twin["Digital Twin"]
    end

    subgraph AI["AI Workloads"]
        Ollama["Ollama"]
        VLLM["vLLM"]
        Models["Foundation Models"]
    end

    subgraph Observability["Observability"]
        OTel["OpenTelemetry"]
        Prom["Prometheus"]
        Graf["Grafana"]
        Loki["Loki"]
    end

    User --> API
    API --> Capacity
    API --> Cost
    API --> Risk
    API --> Approval
    API --> Twin
    Capacity --> Ollama
    Capacity --> VLLM
    Ollama --> Models
    VLLM --> Models
    Ollama --> OTel
    VLLM --> OTel
    OTel --> Prom
    OTel --> Loki
    Prom --> Graf
    Loki --> Graf
    Twin --> Graf
```

## Logical Layers

- Serving layer: Ollama, vLLM, OpenWebUI, and future model gateway integrations.
- Control plane: FastAPI control API, topology model, metrics, capacity, and cost signals.
- Observability layer: OpenTelemetry GenAI signals, Prometheus, Grafana, and Loki.
- Planning layer: TimesFM forecasting and forecast-driven autoscaling experiments.
- Governance layer: cost governance, risk scoring, approval workflow, and decision pipeline.
- Delivery layer: Terraform bootstrap, Argo CD, Helm, OPA policy gates, and Trivy scans.

## Control API

The control API is the operator-facing interface for platform state:

- `/` for the live operator dashboard (HTML);
- `/health` and `/healthz` for service health;
- `/models` for configuration-driven model backend inventory (`MODEL_INVENTORY_PATH`);
- `/backends/ollama/health`, `/models`, and `/latency` for Ollama probes;
- `/backends/vllm/health`, `/models`, and `/latency` for vLLM OpenAI-compatible probes;
- `/metrics` for Prometheus-compatible metrics;
- `/capacity` for aggregate serving capacity;
- `/cost` for estimated hourly, daily, and monthly cost;
- `/summary` for dashboard-oriented status;
- `/topology` for the digital twin graph with live Ollama and vLLM probe health.

## Observability Architecture

The observability layer is built around operational signals that matter for private inference:

- backend availability;
- model availability;
- request and backend latency;
- capacity available;
- estimated hourly cost;
- logs with Loki and Promtail examples;
- topology context through Grafana.

OpenTelemetry GenAI telemetry is included as a prototype for model name, token usage, latency, tool calls, and estimated cost attributes without storing prompt or response content.

## Forecasting And Capacity Planning

> **Video walkthrough** | Click the animated preview to watch the full 10-second forecast-driven scaling walkthrough.

[![Animated preview of forecast-driven scaling](videos/previews/forecast-driven-scaling.gif)](https://github.com/justrunme/ai-infra-control-plane/releases/download/v2.4.0/forecast-driven-scaling.mp4)

Forecasting is intentionally isolated from production deployment paths:

- TimesFM prototype forecasts latency, request rate, capacity, and hourly cost from sample metrics;
- inference autoscaling simulator turns forecasted demand into replica recommendations;
- Helm autoscaling remains conservative and Kubernetes-native.

This separation keeps the production chart understandable while showing where predictive operations can evolve.

## Digital Twin

> **Video walkthrough** | Click the animated preview to watch the full 10-second digital twin walkthrough.

[![Animated preview of the AI infrastructure digital twin](videos/previews/digital-twin.gif)](https://github.com/justrunme/ai-infra-control-plane/releases/download/v2.4.0/digital-twin.mp4)

The digital twin represents a live topology model for private AI platform components, their dependencies, health, telemetry, and operational signals. It provides the context needed to evaluate capacity planning scenarios before applying a change to the real AI cluster.

## Governance Architecture

Governance is modeled as a staged decision pipeline.

```mermaid
flowchart LR
    Request["AI Request"]
    Cost["Cost Analysis"]
    Risk["Risk Analysis"]
    Capacity["Capacity Check"]
    Decision{"Policy Engine"}
    Allow["ALLOW"]
    Warn["WARN"]
    Block["BLOCK"]

    Request --> Cost
    Request --> Risk
    Request --> Capacity
    Cost --> Decision
    Risk --> Decision
    Capacity --> Decision
    Decision --> Allow
    Decision --> Warn
    Decision --> Block
```

The stages are:

- Cost governance: `allow`, `warn`, or `block` based on team budget, model approval, hourly cost, and forecasted monthly cost.
- Risk scoring: `0-100` score with `low`, `medium`, `high`, or `critical` level.
- Approval workflow: `allow`, `approval_required`, or `block` based on production usage, external providers, high-risk actions, ownership, and policy results.
- Pipeline verdict: final `allow`, `approval_required`, or `block`.

## GitOps And Deployment

The delivery path is designed for reviewable infrastructure changes:

```mermaid
flowchart LR
    Dev["Developer"]
    Git["Git Repository"]
    Actions["GitHub Actions"]
    Registry["Container Registry"]
    Argo["Argo CD"]
    Cluster["Kubernetes Cluster"]

    Dev --> Git
    Git --> Actions
    Actions --> Registry
    Registry --> Argo
    Argo --> Cluster
```

The repository includes a Terraform k3s bootstrap example, Argo CD application manifest, production-hardened Helm chart (ServiceAccount, ConfigMap inventory, PDB, optional ServiceMonitor/Ingress/NetworkPolicy), and policy checks against rendered Kubernetes manifests. Container images are built and pushed to GHCR on every merge to `main`, signed with cosign, and accompanied by an SPDX SBOM.

## Security Controls

Security controls are split into CI, manifest, and AI-operation layers:

- Trivy scans repository files and container images in GitHub Actions;
- Hadolint validates the control API Dockerfile;
- OPA unit tests and Conftest validate rendered Kubernetes manifests;
- Helm chart defaults avoid obvious unsafe deployment patterns (non-root, read-only root FS, dropped capabilities);
- Release workflow publishes cosign-signed images with SBOM artifacts;
- governance modules block or require review for unsafe AI operations.

## Extension Points

The next realistic extensions are:

- OpenWebUI deployment notes and health checks;
- model gateway enforcement point for governance verdicts;
- live Prometheus query integration for governance inputs;
- GitHub environment or Argo CD approval integration;
- probe result caching to reduce synchronous backend calls on `/metrics` and `/topology`.
