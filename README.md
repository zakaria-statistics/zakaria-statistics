<h1 align="center">Zakaria El Moumnaoui</h1>

<p align="center"><b>Senior Cloud DevOps Engineer</b> — Infrastructure · Automation · AI Platforms</p>
<p align="center">📍 Casablanca, Morocco · 🎓 MSc Big Data & Cloud Computing · FR / EN</p>

```yaml
# kubectl describe engineer zakaria
apiVersion: careers/v1
kind: Engineer
metadata:
  name: zakaria-el-moumnaoui
  labels:
    cloud: azure | aws | hybrid
    k8s: aks | eks | bare-metal
spec:
  experience: 5+ years
  principles:
    - Everything as code — infra, policy, pipelines, docs
    - Build once, promote many; gates before environments
    - If it isn't monitored, it isn't in production
status:
  currently: LLMOps — agents, MCP, self-hosted inference on K8s
  homelab: Proxmox cluster wired to Azure over a Tailscale mesh
```

## 🏗️ Infrastructure

![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4) ![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white) ![Proxmox](https://img.shields.io/badge/Proxmox-E57000?logo=proxmox&logoColor=white)

Cloud platforms engineered as code — modular Terraform, multi-env isolation, policy guardrails, remote state.

- **[multi-envs-azure-infra](https://github.com/zakaria-statistics/multi-envs-azure-infra)** — modular Terraform for multi-environment Azure with remote state and per-env isolation
- **[azure-proxmox-hybrid](https://github.com/zakaria-statistics/azure-proxmox-hybrid)** — AKS ↔ Proxmox homelab over a Tailscale mesh: hybrid observability without cloud egress bills
- **[kube-manifests](https://github.com/zakaria-statistics/kube-manifests)** — Kubernetes + Vault lab: AppRole auth, service-account binding, KMS auto-unseal
- **[proxcenter-ui](https://github.com/zakaria-statistics/proxcenter-ui)** — a vCenter-style web console for managing multiple Proxmox clusters from one pane of glass

## ⚙️ Automation & Delivery

![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?logo=gitlab&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white) ![ArgoCD](https://img.shields.io/badge/Argo%20CD-EF7B4D?logo=argo&logoColor=white) ![Vault](https://img.shields.io/badge/Vault-FFEC6E?logo=vault&logoColor=black)

CI/CD delivery chains with security gates (SAST · SCA · DAST · secrets), GitOps promotion, dynamic secrets.

- **[python-reports](https://github.com/zakaria-statistics/python-reports)** — LLM-assisted CI security reporter: SonarQube, SpotBugs, Dependency-Check & Gitleaks noise → one prioritized remediation report
- **[gitlab-cicd-workflow](https://github.com/zakaria-statistics/gitlab-cicd-workflow)** — branching strategy, release process and CI/CD workflow docs for multi-stack teams
- **[gitops-production-end-to-end](https://github.com/zakaria-statistics/gitops-production-end-to-end)** — pull-based delivery with ArgoCD, from commit to production
- **[idempotent-infra](https://github.com/zakaria-statistics/idempotent-infra)** — Ansible patterns for configuration that converges instead of drifts

## 🧠 AI / LLMOps

![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white) ![NVIDIA](https://img.shields.io/badge/NVIDIA%20GPU-76B900?logo=nvidia&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

Self-hosted AI platforms: GPU infrastructure as code, local inference, RAG systems, agents & MCP.

- **[docai](https://github.com/zakaria-statistics/docai)** — document-processing CLI with RAG, chat and summarization — LangChain, ChromaDB, Ollama, fully local
- **[rag-architecture](https://github.com/zakaria-statistics/rag-architecture)** — RAG broken down from first principles to production patterns, as runnable modules
- **[llm-terra-azure](https://github.com/zakaria-statistics/llm-terra-azure)** / **[llm-terra-aws](https://github.com/zakaria-statistics/llm-terra-aws)** — GPU inference nodes as code: NVIDIA stack via cloud-init on Azure NC / AWS G, spot-friendly

## How it fits together

```mermaid
flowchart LR
    G["Git (IaC + GitOps repos)"] -- ArgoCD --> K
    subgraph cloud ["☁️ Azure / AWS"]
        K["AKS / EKS"] --> GPUs["GPU node pools"]
    end
    subgraph lab ["🏠 Proxmox homelab"]
        O["Prometheus · Grafana · Loki"]
        L["Ollama · RAG"]
    end
    K -- "Grafana Alloy" --> O
    cloud <--> |"Tailscale mesh"| lab
```

## 📜 Certifications & reach

Anthropic (Claude API · MCP · Agent Skills · Claude Code) · IBM (Docker, Kubernetes & OpenShift) · AWS Fundamentals

[LinkedIn](https://www.linkedin.com/in/zakariaelmoumnaoui/) · zakariaelmoumnaoui96@gmail.com
