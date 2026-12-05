## Project Structure

payments-app/
├── cicd/
│   └── jenkins/              # Jenkins CI/CD pipeline definitions (Jenkinsfile)
├── gitops/
│   └── apps/                 # ArgoCD Application manifests for GitOps sync
├── helm/
│   ├── payments-backend/     # Helm chart for backend API service
│   ├── payments-frontend/    # Helm chart for React/Vite frontend
│   ├── payments-worker/      # Helm chart for background worker service
│   └── support-ai-agent/     # Helm chart for FastAPI AI support agent
├── services/
│   ├── ai-agent/             # Python FastAPI + LangChain/AWS AI support service
│   ├── backend/              # Core payments backend service
│   ├── frontend/             # React + Vite web UI
│   └── worker/               # Asynchronous payment processing worker
└── terraform/
    ├── environments/         # Environment-specific AWS configurations (dev/prod)
    └── modules/              # Reusable Terraform IaC modules

# Payments App – Cloud-Native DevOps & AIOps Platform

A full-stack, cloud-native payments application built with an integrated AI support agent, automated AWS infrastructure provisioning, GitOps continuous delivery, and full-stack observability.

## Architecture Overview

- **Frontend:** React + Vite
- **AI Support Service (`support-ai-agent`):** Python FastAPI, LangChain (`langchain`, `langchain-aws`), `boto3`, and `prometheus-client`
- **Database:** PostgreSQL
- **Infrastructure as Code (IaC):** Terraform on AWS (VPC, EKS/EC2, IAM, S3, DynamoDB state locking)
- **Containerization & Orchestration:** Docker, Kubernetes, Helm
- **GitOps & CI/CD:** ArgoCD, Jenkins
- **Monitoring & Observability:** Prometheus & Grafana

## Prerequisites

- AWS CLI configured with appropriate IAM permissions
- Terraform (>= 1.5)
- Docker & Docker Compose
- `kubectl` and Helm (>= 3.x)
- Python 3.10+ and Node.js 18+

## Local Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Maheshue25/payments-app.git](https://github.com/Maheshue25/payments-app.git)
   cd payments-app
