# Hi, I'm Sudheesh 👋

**DevOps Engineer** with deep expertise in **Linux system architecture and administration**, based in **Doha, Qatar**.
I build and run cloud and on-premises infrastructure on **Azure** and **RHEL**, and automate everything I touch,
from Terraform landing zones and Azure DevOps pipelines to Ansible patching of RHEL fleets with Red Hat Satellite.

- 🏗️ Infrastructure as Code: Terraform, Bicep, Azure landing zones, AKS
- 🚀 CI/CD: Azure DevOps multi-stage pipelines, GitHub Actions, GitOps with Argo CD
- 🐧 Linux: RHEL 8/9 at scale, Satellite content lifecycle, CIS hardening, systemd automation
- 📈 Observability: Prometheus, Grafana, Alertmanager, Loki, Azure Monitor
- 🔐 DevSecOps: policy as code (OPA), image scanning, SBOMs, signed images, secret scanning
- 🏦 Banking security: PCI DSS v4.0.1 controls, HSM key management, tokenization, mTLS, Vault, QCB data residency
- ⚡ GPU computing: CUDA C++ kernels on AKS GPU nodes
- 🛡️ Background in **oil & gas Permit-to-Work and HSE** (NEBOSH IGC): I bring a safety-first, change-controlled mindset to production systems

## Tech stack

![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Red Hat](https://img.shields.io/badge/RHEL-EE0000?style=for-the-badge&logo=redhat&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

## About this portfolio

My production work lives in private company repositories I can't publish, including the **Kalambi private
banking platform** at Redefine Technologies (Azure infrastructure, Azure DevOps pipelines, Terraform/Bicep)
and the **H2O trading application** at Ionob Technologies (CI/CD, multi-environment Terraform, monitoring).

In December 2026 I rebuilt the key patterns from that work here in the open, so they can be reviewed: each
repository is tested in CI, several deploy for real on every run, and they're maintained continuously with
automated dependency updates.

## Live proof

> Every push and every week, a real Kubernetes cluster is created in CI, Argo CD deploys my GitOps repo,
> the app is smoke-tested and self-healing is proven.
> **All apps Synced + Healthy · deleted Deployment restored from Git in ~8 s** → [latest run](https://github.com/sudhi4devops/k8s-argocd-gitops/actions/runs/48009929656)
>
> A failover drill kills a PostgreSQL primary under load every week: **RTO 3.3 s, 0 committed transactions
> lost** → [banking-resilience-dr](https://github.com/sudhi4devops/banking-resilience-dr/actions/workflows/ci.yml)

## Featured projects

How they fit together: a **landing zone** and **AKS platform** built with Terraform, apps shipped through
**secure CI/CD** and **GitOps**, servers **patched and hardened** with Ansible, everything **monitored**, and
**policy as code** guarding every change.

| Area | Project | Highlights |
|---|---|---|
| ☁️ Azure IaC | [azure-landing-zone-terraform](https://github.com/sudhi4devops/azure-landing-zone-terraform) | Hub-and-spoke, default-deny NSGs, remote state, OIDC pipeline, tflint + checkov |
| ☁️ Azure IaC | [bicep-azure-webapp-iac](https://github.com/sudhi4devops/bicep-azure-webapp-iac) | App Service + SQL + Key Vault wired with managed identity, what-if on PRs |
| ⚙️ CI/CD | [azure-devops-multistage-pipelines](https://github.com/sudhi4devops/azure-devops-multistage-pipelines) | Reusable ADO YAML templates, approvals, blue/green slot swaps, template linter |
| ☸️ Kubernetes | [aks-terraform-gitops](https://github.com/sudhi4devops/aks-terraform-gitops) | AKS with CNI Overlay + Cilium, workload identity, Argo CD bootstrap |
| ☸️ GitOps | [k8s-argocd-gitops](https://github.com/sudhi4devops/k8s-argocd-gitops) | App-of-apps, Kustomize overlays, hardened workloads, promotion flow |
| 🐳 Containers | [python-microservice-cicd](https://github.com/sudhi4devops/python-microservice-cicd) | Trivy, SBOM, cosign signing, GHCR, automatic GitOps promotion |
| 🐧 Linux | [ansible-rhel-patching](https://github.com/sudhi4devops/ansible-rhel-patching) | Rolling RHEL patching with Satellite, pre/post checks, reports, Molecule tests |
| 🐧 Linux | [ansible-rhel-hardening](https://github.com/sudhi4devops/ansible-rhel-hardening) | CIS-aligned baseline, OpenSCAP scanning, Molecule tests |
| 🐧 Linux | [linux-ops-automation](https://github.com/sudhi4devops/linux-ops-automation) | Health checks, verified backups to Azure Blob, systemd timers, bats tests |
| 📈 Observability | [observability-stack](https://github.com/sudhi4devops/observability-stack) | Prometheus/Grafana/Loki, unit-tested alert rules, runbooks |
| 🔁 Migration | [onprem-to-azure-migration-toolkit](https://github.com/sudhi4devops/onprem-to-azure-migration-toolkit) | Discovery, right-sizing, 6R strategy, dependency-based waves, cutover runbooks |
| 🔐 DevSecOps | [devsecops-policy-as-code](https://github.com/sudhi4devops/devsecops-policy-as-code) | OPA/Conftest guardrails, reusable policy gate, gitleaks, Trivy |

## Banking & regulated-industry projects

Built around what banks in Qatar and the GCC assess: **PCI DSS v4.0.1**, **QCB cloud and data-residency
regulations**, encryption and key custody, audit evidence and proven recovery.

| Area | Project | Highlights |
|---|---|---|
| 🏦 Secure cloud | [banking-secure-landing-zone](https://github.com/sudhi4devops/banking-secure-landing-zone) | Private endpoints only, HSM-backed customer-managed keys, Firewall Premium IDPS, WORM audit logs, Qatar data-residency policy |
| 🔐 Encryption | [payments-api-encryption](https://github.com/sudhi4devops/payments-api-encryption) | Card tokenization, envelope encryption with key rotation, mutual TLS, tamper-evident audit trail |
| 🔑 Secrets & PKI | [vault-pki-secrets-management](https://github.com/sudhi4devops/vault-pki-secrets-management) | Vault transit encryption, 24h mTLS certificates, 1h dynamic DB credentials, separation of duties |
| 📋 Compliance | [banking-devsecops-compliance](https://github.com/sudhi4devops/banking-devsecops-compliance) | Four-eyes gates, signed commits, SLSA provenance, automated PCI DSS evidence, post-quantum crypto inventory |
| ⚡ GPU / CUDA | [cuda-fraud-detection-gpu](https://github.com/sudhi4devops/cuda-fraud-detection-gpu) | CUDA C++ fraud-scoring kernel with CPU fallback, AKS GPU node pool |
| 🛟 Resilience | [banking-resilience-dr](https://github.com/sudhi4devops/banking-resilience-dr) | Failover drill measuring RTO 3.3s / RPO 0, canary rollbacks on SLO breach, chaos game days |

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sudheesh-a-m813107248)

Open to **DevOps / Cloud Infrastructure / Linux platform** roles in Qatar and the GCC.
