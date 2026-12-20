<h1 align="center">Zakaria El Moumnaoui</h1>

<p align="center"><b>Cloud and DevSecOps Engineer</b> — Infrastructure · Automation · AI Platforms</p>
<p align="center">📍 Casablanca, Morocco · 🎓 Master’s in Big Data & Cloud Computing · FR / EN</p>

```yaml
# kubectl describe engineer zakaria
apiVersion: careers/v1
kind: Engineer
metadata:
  name: zakaria-el-moumnaoui
  labels:
    cloud: azure
    k8s: kubeadm, self-hosted
spec:
  experience: software development, then DevOps, since 2022
  principles:
    - Everything as code — infra, policy, pipelines, docs
    - Build once, promote many; gates before environments
    - If it isn't monitored, it isn't in production
status:
  learning: container security, AZ-104, CKA
  homelab: Kubernetes on Proxmox, plus a GPU VM for local models
```

## 🏗️ Infrastructure

![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4) ![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white) ![Proxmox](https://img.shields.io/badge/Proxmox-E57000?logo=proxmox&logoColor=white)

Labs built as code: modular Terraform, separate environments, policies and remote state.

- **[multi-envs-azure-infra](https://github.com/zakaria-statistics/multi-envs-azure-infra)** — Terraform network and compute modules for Azure, with separate dev and prod settings
- **[azure-policies](https://github.com/zakaria-statistics/azure-policies)** — Terraform modules for Azure with remote state, Key Vault secrets and custom policies
- **[azure-homelab-hybrid](https://github.com/zakaria-statistics/azure-homelab-hybrid)** — Terraform for an Azure Kubernetes cluster that sends its metrics to my homelab over a private network
- **[security-networking](https://github.com/zakaria-statistics/security-networking)** — labs on how packets move through iptables and Kubernetes

## ⚙️ Automation & Delivery

![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?logo=gitlab&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white) ![ArgoCD](https://img.shields.io/badge/Argo%20CD-EF7B4D?logo=argo&logoColor=white) ![Vault](https://img.shields.io/badge/Vault-FFEC6E?logo=vault&logoColor=black)

Delivery pipelines with tests and security checks (SAST · SCA · DAST · secrets), and GitOps in the homelab.

- **[python-reports](https://github.com/zakaria-statistics/python-reports)** — turns the output of several security scanners into one prioritised list of fixes, using a language model
- **[vault-dynamic-credentials](https://github.com/zakaria-statistics/vault-dynamic-credentials)** — Vault gives each Kubernetes workload a database password that expires after a few hours
- **[e-bank-microservices-refactor](https://github.com/zakaria-statistics/e-bank-microservices-refactor)** — Spring Boot microservices with a Jenkins pipeline that builds images and deploys to Kubernetes
- **[gitops-vault](https://github.com/zakaria-statistics/gitops-vault)** — Argo CD keeps Vault and Kafka matching this repository. A lab, with Vault in dev mode
- **[ansible-config-project](https://github.com/zakaria-statistics/ansible-config-project)** — builds a Kubernetes cluster from bare machines with Ansible

## 🧠 AI

![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white) ![NVIDIA](https://img.shields.io/badge/NVIDIA%20GPU-76B900?logo=nvidia&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

Experiments with local models, RAG, agents and MCP.

- **[docai](https://github.com/zakaria-statistics/docai)** — command-line tool to search, summarise and chat with documents, using LangChain, ChromaDB and Ollama
- **[rag-architecture](https://github.com/zakaria-statistics/rag-architecture)** — RAG broken down from first principles, as small runnable modules
- **[llm-terra-azure](https://github.com/zakaria-statistics/llm-terra-azure)** / **[llm-terra-aws](https://github.com/zakaria-statistics/llm-terra-aws)** — Terraform for a VM that runs Open WebUI with Ollama, with an optional GPU on Azure

## How it fits together

High-level design for hybrid cloud connectivity. Azure runs workloads, and the homelab keeps the monitoring.

```mermaid
flowchart LR
    ADM["👤 Admin laptop"]
    GIT["📦 Git repositories"]

    subgraph AZ ["☁️ Azure"]
        direction TB
        POL["🛡️ Azure Policy<br/>tags · regions · VM sizes"]
        subgraph VNET ["VNet 10.0.0.0/16"]
            direction TB
            subgraph AKS ["AKS cluster"]
                APP["Workloads"] --> ALLOY["Grafana Alloy"]
                TSA["Tailscale router"]
            end
            VGW["VPN gateway<br/>optional"]
        end
        POL -.-> VNET
    end

    subgraph LAB ["🏠 Proxmox homelab"]
        direction TB
        TSL["Tailscale router"]
        subgraph K8S ["Kubernetes (kubeadm)"]
            direction TB
            PROM["Prometheus"] --> GRAF["Grafana"]
            ARGO["Argo CD"]
        end
        GPU["GPU VM<br/>Ollama"]
        TSL --> PROM
    end

    ALLOY -- metrics --> TSA
    TSA == "🔒 Tailscale, encrypted" ==> TSL
    VGW -. "IPsec, alternative path" .-> LAB
    ADM -. "🔒 Tailscale" .-> TSL
    GIT -- "Terraform" --> AZ
    GIT -- "GitOps" --> ARGO
```

The Terraform for the Azure side is in [azure-homelab-hybrid](https://github.com/zakaria-statistics/azure-homelab-hybrid).

## 📜 Certifications & reach

![Anthropic: Claude API](https://img.shields.io/badge/Anthropic-Claude%20API-D97757?logo=anthropic&logoColor=white) ![Anthropic: MCP](https://img.shields.io/badge/Anthropic-MCP-D97757?logo=modelcontextprotocol&logoColor=white) ![Anthropic: Agent Skills](https://img.shields.io/badge/Anthropic-Agent%20Skills-D97757?logo=anthropic&logoColor=white) ![Anthropic: Claude Code](https://img.shields.io/badge/Anthropic-Claude%20Code-D97757?logo=claude&logoColor=white)

![KodeKloud: Terraform](https://img.shields.io/badge/KodeKloud-Terraform-844FBA?logo=terraform&logoColor=white) ![KodeKloud: GitLab CI/CD](https://img.shields.io/badge/KodeKloud-GitLab%20CI/CD-FC6D26?logo=gitlab&logoColor=white)

![IBM: Docker](https://img.shields.io/badge/IBM-Docker-2496ED?logo=docker&logoColor=white) ![IBM: Kubernetes & OpenShift](https://img.shields.io/badge/IBM-Kubernetes%20%26%20OpenShift-EE0000?logo=redhatopenshift&logoColor=white) ![IBM: 🗄️ SQL](https://img.shields.io/badge/IBM-%F0%9F%97%84%EF%B8%8F%20SQL-052FAD)

![Cisco: Networking Essentials](https://img.shields.io/badge/Cisco-Networking%20Essentials-1BA0D7?logo=cisco&logoColor=white) ![Cisco: Linux Unhatched](https://img.shields.io/badge/Cisco-Linux%20Unhatched-1BA0D7?logo=linux&logoColor=white)

[Portfolio](https://zak.infra-ia.com) · [LinkedIn](https://www.linkedin.com/in/zakariaelmoumnaoui/) · zakariaelmoumnaoui96@gmail.com
