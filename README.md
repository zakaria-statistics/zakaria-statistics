# Zakaria El Moumnaoui

**Cloud and DevSecOps Engineer** in Casablanca, Morocco. I work in English and French.

I build delivery pipelines with testing and security checks built in. I’ve worked in DevOps since 2022: first at MTS System, then at We Are Beebay since February 2024, delivering business applications for a large retail client. I’m open to new roles, in Casablanca or remote.

[Portfolio](https://zak.infra-ia.com) | [LinkedIn](https://www.linkedin.com/in/zakariaelmoumnaoui/) | [Blog](https://infra-ia.com) | [Email](mailto:zakariaelmoumnaoui96@gmail.com)

## Work, in three case studies

- [Security checks inside the delivery pipeline](https://zak.infra-ia.com/work/security-pilot): automated checks on a pilot application, and a clear way to decide what each finding means.
- [Modernising business applications, with tests that guard behaviour](https://zak.infra-ia.com/work/application-modernisation): pipelines, release testing and deployment for a rebuilt legacy application and new ones.
- [Private Azure access for business applications](https://zak.infra-ia.com/work/azure-foundation): a target network design, and a contribution to moving file storage to Azure Blob Storage.

## How a release moves

```mermaid
flowchart LR
    A[Build] --> B[Test] --> C[Secure] --> D[Accept] --> E[Deploy] --> F[Observe]
```

A simplified view: some checks repeat, and some run after a staging deployment.

| | At work | Homelab |
|---|---|---|
| **Build** | GitHub Actions, GitLab CI, Docker | |
| **Test** | Cucumber, REST Assured, Selenium | |
| **Secure** | CodeQL, SonarQube, Trivy, Gitleaks, OWASP ZAP, DefectDojo | |
| **Accept** | Docker Compose on VMs, release qualification | |
| **Deploy** | Workloads on a client-run Kubernetes cluster, Docker Compose, Ansible, NGINX | kubeadm, Helm, Argo CD, Traefik, Terraform |
| **Observe** | Linux, network and SQL Server diagnosis | Prometheus, Grafana, Loki, Beyla |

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

A Proxmox server running a three-node Kubernetes cluster, with Traefik, Argo CD, Infisical, Prometheus, Grafana and Loki, Vault for learning, plus a GPU virtual machine for language models.

## Learning now

Container security, after code scanning, dependencies, secret detection and dynamic testing. Preparing for AZ-104 and CKA.
