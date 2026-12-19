# Zakaria El Moumnaoui

**DevSecOps and Cloud Engineer** in Casablanca, Morocco. I work in English and French.

I help take applications from commit to production, with security checks along the way. I’ve worked at We Are Beebay since February 2024, delivering business applications for a large retail client. I’m open to new roles, in Casablanca or remote.

[Portfolio](https://zak.infra-ia.com) | [LinkedIn](https://www.linkedin.com/in/zakariaelmoumnaoui/) | [Blog](https://infra-ia.com) | [Email](mailto:zakariaelmoumnaoui96@gmail.com)

## How a release moves

```mermaid
flowchart LR
    A[Build] --> B[Test] --> C[Secure] --> D[Accept] --> E[Deploy] --> F[Observe]
```

| | At work | Homelab and learning |
|---|---|---|
| **Build** | Docker, GitLab CI, GitHub Actions | Jenkins |
| **Test** | Automated tests in CI | |
| **Secure** | Security checks in CI | SonarQube, SpotBugs, Dependency-Check, Gitleaks, OWASP ZAP |
| **Accept** | Docker Compose on VMs, release qualification | |
| **Deploy** | Workloads on a client-run Kubernetes cluster | kubeadm, Helm, Argo CD, Traefik, Terraform, Ansible |
| **Observe** | | Prometheus, Grafana, Loki, Beyla |

## Code to read first

These are personal and learning projects. Client code stays private.

| Project | What it shows |
|---|---|
| [python-reports](https://github.com/zakaria-statistics/python-reports) | Turns the output of several security scanners into one prioritised list of fixes, using a language model |
| [azure-policies](https://github.com/zakaria-statistics/azure-policies) | Terraform for Azure: separate dev and prod, remote state, Key Vault secrets, custom policies |
| [IDP-ecosystem](https://github.com/zakaria-statistics/IDP-ecosystem) | Includes a question-answering app over documents, from its Dockerfile to a gated deploy and a Grafana dashboard |
| [sre-stack-kube](https://github.com/zakaria-statistics/sre-stack-kube) | A metrics and logs stack in plain Kubernetes manifests |
| [security-networking](https://github.com/zakaria-statistics/security-networking) | How packets move through iptables and Kubernetes |
| [docai](https://github.com/zakaria-statistics/docai) | Search, summarise and chat with documents using local models |

## At home

A Proxmox server running a three-node Kubernetes cluster, with Traefik, Argo CD, Vault, Infisical, Prometheus, Grafana and Loki, plus a GPU virtual machine for speech and language models.

## Learning now

Container security, after code scanning, dependencies, secret detection and dynamic testing. Preparing for AZ-104 and CKA.
