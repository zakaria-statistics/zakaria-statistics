# Zakaria El Moumnaoui

**DevSecOps and Cloud Engineer** in Casablanca, Morocco. I work in English and French.

I help take applications from commit to production, with security checks along the way. I’ve worked in DevOps since 2022: first at MTS System, then at We Are Beebay since February 2024, delivering business applications for a large retail client. I’m open to new roles, in Casablanca or remote.

[Portfolio](https://zak.infra-ia.com) | [LinkedIn](https://www.linkedin.com/in/zakariaelmoumnaoui/) | [Blog](https://infra-ia.com) | [Email](mailto:zakariaelmoumnaoui96@gmail.com)

## How a release moves

```mermaid
flowchart LR
    A[Build] --> B[Test] --> C[Secure] --> D[Accept] --> E[Deploy] --> F[Observe]
```

| | At work | Homelab and learning |
|---|---|---|
| **Build** | Docker, GitLab CI, GitHub Actions, Jenkins | |
| **Test** | Automated tests in CI | |
| **Secure** | Security checks in CI, SonarQube quality gates | SpotBugs, Dependency-Check, Gitleaks, OWASP ZAP |
| **Accept** | Docker Compose on VMs, release qualification | |
| **Deploy** | Workloads on a client-run Kubernetes cluster, NGINX, Ansible | kubeadm, Helm, Argo CD, Traefik, Terraform |
| **Observe** | | Prometheus, Grafana, Loki, Beyla |

## Code to read first

These are personal and learning projects. Client code stays private.

| Project | What it shows |
|---|---|
| [python-reports](https://github.com/zakaria-statistics/python-reports) | Turns the output of several security scanners into one prioritised list of fixes, using a language model |
| [azure-policies](https://github.com/zakaria-statistics/azure-policies) | Terraform modules for Azure with separate dev and prod, remote state, Key Vault secrets and custom policies |
| [ansible-config-project](https://github.com/zakaria-statistics/ansible-config-project) | Builds a Kubernetes cluster from bare machines: system setup, containerd, control plane, then workers |
| [gitops-vault](https://github.com/zakaria-statistics/gitops-vault) | Argo CD watches this repository and keeps Vault and Kafka in the cluster matching it. A lab, with Vault in dev mode |
| [security-networking](https://github.com/zakaria-statistics/security-networking) | Labs and notes on how packets move through iptables and Kubernetes, with scripts that compare a machine before and after a change |
| [docai](https://github.com/zakaria-statistics/docai) | A command-line tool to search, summarise and chat with documents using local models |

## At home

A Proxmox server running a three-node Kubernetes cluster, with Traefik, Argo CD, Vault, Infisical, Prometheus, Grafana and Loki, plus a GPU virtual machine for speech and language models.

## Learning now

Container security, after code scanning, dependencies, secret detection and dynamic testing. Preparing for AZ-104 and CKA.
