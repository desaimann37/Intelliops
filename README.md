# IntelliOps 🤖⚙️

> An agentic, self-healing MLOps platform — a multi-agent system built on **LangGraph** that automates the full machine learning lifecycle on **Kubernetes**, with GitOps delivery, CI/CD, experiment tracking, and full-stack observability.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![LangGraph](https://img.shields.io/badge/LangGraph-orchestration-green.svg)](https://github.com/langchain-ai/langgraph)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-deployed-326CE5.svg)](https://kubernetes.io/)
[![Live](https://img.shields.io/badge/demo-man--builds--intelliops.me-success.svg)](https://man-builds-intelliops.me)

🌐 **Live platform:** [man-builds-intelliops.me](https://man-builds-intelliops.me) (served securely via Cloudflare Tunnel + Zero Trust)

---

## Overview

IntelliOps is a production-grade MLOps control plane driven by a team of **5 specialized AI agents** that coordinate through a LangGraph state machine. Instead of stitching together disconnected scripts, IntelliOps treats ML operations as an agentic workflow: agents observe the system, reason about what needs to happen, and act — triggering retraining, promoting models, opening alerts, and remediating drift autonomously.

The platform runs entirely on Kubernetes and follows GitOps principles, so the cluster's desired state is always declared in Git and continuously reconciled.

## ✨ Key Features

- **Multi-agent orchestration** — 5 cooperating agents coordinated by a LangGraph graph with shared state and conditional routing.
- **GitOps delivery** — ArgoCD continuously reconciles the cluster against the Git source of truth.
- **CI/CD automation** — Jenkins pipelines handle build, test, and image publishing.
- **Experiment tracking & model registry** — MLflow logs runs, metrics, artifacts, and manages model versions/stages.
- **Full-stack observability** — Prometheus scrapes metrics; Grafana dashboards visualize cluster, model, and pipeline health.
- **Secure public access** — Cloudflare Tunnel + Zero Trust exposes the platform without opening inbound ports.

## 🧠 The Agents

> *Note: confirm/adjust the exact roles below to match your implementation.*

| Agent | Responsibility |
|-------|----------------|
| **Monitoring Agent** | Watches model performance, data drift, and system metrics; raises signals when thresholds are breached. |
| **Diagnosis Agent** | Reasons about incoming signals to determine root cause (data issue, model decay, infra fault). |
| **Retraining Agent** | Kicks off training jobs, logs runs to MLflow, and evaluates candidate models against baselines. |
| **Deployment Agent** | Promotes validated models, updates manifests, and lets ArgoCD roll out the change via GitOps. |
| **Remediation Agent** | Executes self-healing actions and escalates/alerts when autonomous recovery isn't possible. |

All agents share a typed LangGraph state object and route between each other based on the system's current condition.

## 🏗️ Architecture

```
                         ┌──────────────────────────────┐
                         │      LangGraph Orchestrator   │
                         │  (5-agent state machine)      │
                         └───────────────┬──────────────┘
                                         │
        ┌────────────┬───────────────────┼───────────────────┬────────────┐
        ▼            ▼                   ▼                    ▼            ▼
   Monitoring   Diagnosis          Retraining           Deployment   Remediation
     Agent        Agent              Agent                 Agent        Agent
        │            │                   │                    │            │
        └────────────┴───────────────────┴───────────────────┴────────────┘
                                         │
   ┌──────────────┬───────────────┬──────┴───────┬───────────────┬──────────────┐
   ▼              ▼               ▼              ▼               ▼              ▼
 MLflow       Prometheus       Grafana        Jenkins        ArgoCD        Kubernetes
(tracking)    (metrics)      (dashboards)    (CI/CD)        (GitOps)       (runtime)

                          ▲  Cloudflare Tunnel + Zero Trust
                          │  (secure public ingress)
                   man-builds-intelliops.me
```

## 🛠️ Tech Stack

| Layer | Tools |
|-------|-------|
| **Agent orchestration** | LangGraph, LangChain, Python 3.11+ |
| **Container orchestration** | Kubernetes, Helm |
| **GitOps** | ArgoCD |
| **CI/CD** | Jenkins |
| **Experiment tracking** | MLflow |
| **Observability** | Prometheus, Grafana |
| **Ingress / networking** | Cloudflare Tunnel, Cloudflare Zero Trust |
| **Backend services** | FastAPI |

## 🚀 Getting Started

### Prerequisites

- A running Kubernetes cluster (e.g. Minikube, kind, or a managed cluster)
- `kubectl` configured to point at your cluster
- `helm` 3.x
- Docker
- Python 3.11+
- (Optional) A Cloudflare account for public tunnel access

### Clone the repository

```bash
git clone https://github.com/desaimann37/intelliops.git
cd intelliops
```

### Set up environment variables

Copy the example env file and fill in your secrets:

```bash
cp .env.example .env
# Edit .env with your LLM API key, MLflow URI, etc.
```

### Deploy to Kubernetes

```bash
# Create the namespace
kubectl create namespace intelliops

# Install platform components via Helm
helm install intelliops ./charts/intelliops -n intelliops

# (GitOps) Let ArgoCD manage the apps
kubectl apply -f argocd/application.yaml
```

### Run the agents locally (development)

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt

python -m intelliops.run
```

> Adjust the commands above to match your actual chart names, paths, and entrypoints.

## 📊 Accessing the Dashboards

| Service | Default local URL |
|---------|-------------------|
| Grafana | `http://localhost:3000` |
| Prometheus | `http://localhost:9090` |
| MLflow | `http://localhost:5000` |
| ArgoCD | `http://localhost:8080` |
| Jenkins | `http://localhost:8081` |

In production these are reachable through the Cloudflare Tunnel at [man-builds-intelliops.me](https://man-builds-intelliops.me).

## 📁 Project Structure

```
intelliops/
├── agents/              # LangGraph agent definitions and graph wiring
├── charts/              # Helm charts for platform components
├── argocd/              # ArgoCD Application manifests (GitOps)
├── jenkins/             # CI/CD pipeline definitions (Jenkinsfile)
├── monitoring/          # Prometheus & Grafana configs/dashboards
├── mlflow/              # MLflow tracking server config
├── src/                 # Core application & FastAPI services
├── k8s/                 # Raw Kubernetes manifests
├── requirements.txt
├── .env.example
└── README.md
```

> Update this tree to reflect your actual repository layout.

## 🗺️ Roadmap

- [ ] Add automated rollback policies for failed model promotions
- [ ] Expand drift detection to cover concept + feature drift
- [ ] Add a chat interface to query agent decisions
- [ ] Multi-model / multi-pipeline support

## 🤝 Contributing

Contributions are welcome! Please open an issue to discuss major changes before submitting a PR.

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.

## 👤 Author

**Mann Mihir Desai**
M.S. Computer Science (Machine Learning), George Mason University

- GitHub: [@desaimann37](https://github.com/desaimann37)
- Portfolio: [man-builds.base44.app](https://man-builds.base44.app)
- Email: desaimann36@gmail.com
