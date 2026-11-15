# Cloud Engineering Toolkit

One toolkit for Microsoft Azure, AWS and Google Cloud. Check templates for security issues, translate services between clouds, plan networks without the maths and generate ready-to-use code in seconds.

Free, open source and private by design: every tool runs in your browser, nothing you type is uploaded, and there is no sign-up.

[![Try it live](https://img.shields.io/badge/Try%20it%20live-Cloud%20Engineering%20Toolkit-2563EB)](https://janeologhadien.github.io/cloud-engineering-toolkit/)
[![License: MIT](https://img.shields.io/badge/license-MIT-15803D)](LICENSE)

**Live site:** [janeologhadien.github.io/cloud-engineering-toolkit](https://janeologhadien.github.io/cloud-engineering-toolkit/)

---

## Who it is for

- **Beginners and students** learning how the cloud fits together, or preparing for Azure, AWS or Google Cloud certifications.
- **Cloud, platform and DevOps engineers** who want quick, correct answers without searching three sets of documentation.
- **Teams in regulated industries** who cannot paste internal network details or templates into online tools that send data to a server.

## What problems it solves

- **Every cloud names the same thing differently.** A virtual machine is Virtual Machines on Azure, EC2 on AWS and Compute Engine on Google Cloud. The comparison tools show all three side by side.
- **Network maths is easy to get wrong.** Overlapping IP ranges and badly sized subnets cause outages that are painful to fix later. The networking tools do the calculations for you.
- **Insecure templates reach production.** The security check catches public storage, open ports, missing encryption and weak access rules before you deploy.
- **Starting from a blank file is slow.** The generators give you correct, consistent starting points for Terraform, Bicep, Kubernetes and CI/CD.

---

## What is inside

The site opens on **Start here**, which shows how Azure, AWS and Google Cloud offer the same building blocks under different names. From there, pick a goal or open a category.

### Security check (44 rules)

Paste, upload or drag in a **Bicep, Terraform or ARM** template and get an instant report scored out of 100. Every issue explains why it matters and shows the exact fix. Results can be filtered by severity (Critical, High, Medium and Low), copied as a summary or downloaded as JSON.

| Category | Rules | What it looks for |
|---|---|---|
| Naming | 4 | Cloud Adoption Framework (CAF) prefixes for storage, Key Vault, NSGs and resource groups |
| Tags | 4 | Environment, Owner, CostCentre and ManagedBy tags |
| Storage security | 4 | Public blob access, HTTPS only, minimum TLS version, network rules |
| Key Vault | 4 | Soft delete, purge protection, RBAC mode, network restriction |
| Networking | 4 | Wildcard rules, SSH or RDP open to the internet, public IPs |
| IAM and RBAC | 3 | Owner role at broad scope, hardcoded credentials, managed identity |
| Observability | 3 | Diagnostic settings, Log Analytics, log retention |
| Encryption | 2 | Encryption at rest, database TLS |
| Compute | 3 | Managed disks, monitoring extensions, VM right-sizing |
| Kubernetes | 4 | AKS RBAC, network policy, autoscaling |
| IaC quality | 4 | Hardcoded secrets, outdated API versions, outputs, parameter descriptions |
| Terraform | 3 | Remote state, provider version pinning, required Terraform version |
| Bicep | 2 | Target scope declared, module usage |

Rules are mapped to the CIS Microsoft Azure Foundations Benchmark and Microsoft CAF naming guidance. The same rules power the [CloudCheck VS Code extension](https://marketplace.visualstudio.com/items?itemName=headspace222-dev.cloudcheck) and the [CloudCheck GitHub Action](https://github.com/janeologhadien/cloudcheck-action).

### Multi-Cloud (5 tools)

| Tool | What it does |
|---|---|
| Cloud Service Mapper | Equivalent services across Azure, AWS and Google Cloud, shown as a colour-coded comparison you can filter by category and highlight by cloud. |
| IAM Concepts Across Clouds | Roles, policies, service accounts and permission models compared across all three clouds. |
| CLI Command Cheat Sheet | Searchable `az`, `aws` and `gcloud` commands for the most common tasks, side by side. |
| Cloud Resource Naming | Resource names that follow Azure CAF, AWS and Google Cloud naming conventions. |
| VM / Instance Type Advisor *(estimate)* | Suggests VM sizes and instance types by vCPU and memory. |

### Networking (6 tools)

| Tool | What it does |
|---|---|
| CIDR Calculator | Network address, broadcast, host range, subnet mask and usable addresses after cloud reservations. |
| Subnet Splitter | Splits a network into equal subnets of any size. |
| CIDR Overlap Detector | Finds overlapping ranges before you connect networks with peering, VPN or Transit Gateway. |
| IP in Subnet Check | Confirms whether an IP address falls inside a range. |
| VPC / VNet Subnet Planner | Lays out a full address plan using hub-spoke, AWS multi-tier or Google shared VPC patterns. |
| Firewall Rule Builder | Builds Azure NSG, AWS Security Group or Google Cloud firewall rules and exports them as Bicep, Terraform or CLI. |

### Infrastructure as Code (5 tools)

| Tool | What it does |
|---|---|
| Terraform Module Scaffold | A complete module (`main.tf`, `variables.tf`, `outputs.tf`) for common Azure, AWS and Google Cloud resources. |
| Terraform Remote Backend | Remote state configuration for Azure Blob Storage, AWS S3 or Google Cloud Storage, with locking. |
| CI/CD Pipeline Generator | GitHub Actions or Azure Pipelines YAML for Terraform or Bicep, using OIDC so no secrets are stored. |
| Bicep Module Scaffold | Bicep modules with secure defaults for Storage, Key Vault, VNet and AKS. |
| Bicep Parameters File | A `.bicepparam` or `parameters.json` file for any environment. |

### Kubernetes (3 tools)

| Tool | What it does |
|---|---|
| Deployment Manifest Generator | Kubernetes Deployment YAML with resource limits, health probes and a security context. |
| Managed K8s Node Pool Advisor *(estimate)* | Suggests node pool size, machine type and autoscaler settings for AKS, EKS or GKE. |
| Helm Chart Scaffold | A minimal Helm chart with `values.yaml`, deployment and service templates. |

### Cost (3 tools)

| Tool | What it does |
|---|---|
| Reserved vs On-Demand Savings *(estimate)* | Estimated savings from reserved or committed use pricing over one and three years. |
| Budget Alert Advisor | Suggested budget alert thresholds, plus the IaC or CLI command to create them. |
| Chargeback Report Builder | A cost chargeback CSV from team names and monthly spend, ready to share with finance. |

Tools marked *(estimate)* use typical sizes and discounts, last checked November 2026. Always confirm with the official [Azure](https://azure.microsoft.com/pricing/calculator/), [AWS](https://calculator.aws/) or [Google Cloud](https://cloud.google.com/products/calculator) pricing calculators.

### Quick reference

Lookup tables for Azure regions, well-known network ports and common Azure service limits.

---

## How to use it

**Online:** open the [live site](https://janeologhadien.github.io/cloud-engineering-toolkit/). It works on desktop and mobile. Use the **Tools** menu (on the left on desktop, along the top on mobile) to switch between categories.

**Offline:** download `index.html` and open it in any modern browser. There is no server, build step or install.

`cloud-toolkit.html` is the earlier version of the toolkit and is kept for reference only.

---

## Privacy

Everything runs locally in your browser. Templates, IP ranges and other inputs are never sent anywhere or stored.

## Contributing

Suggestions and fixes are welcome. Open an issue or a pull request, especially if a service name, limit or price has changed.

## Licence

[MIT](LICENSE). Free to use, change and share.

---

Built by [Jane Ologhadien](https://janeologhadien.github.io/). If you find it useful, a star on the repo helps other engineers find it.
