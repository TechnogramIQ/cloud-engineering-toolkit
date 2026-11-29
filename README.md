# Cloud Engineering Toolkit

**Free browser-based tools for Microsoft Azure, AWS and Google Cloud.**

Check infrastructure templates for security issues, translate services between clouds, plan networks without the maths and generate ready-to-use code in seconds.

[![Open the toolkit](https://img.shields.io/badge/Open%20the%20toolkit-technogramiq.github.io-2563EB?style=for-the-badge)](https://technogramiq.github.io/cloud-engineering-toolkit/)

![Azure](https://img.shields.io/badge/Azure-0369A1?logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-C2410C?logo=amazonwebservices&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-1A56DB?logo=googlecloud&logoColor=white)
![Runs in your browser](https://img.shields.io/badge/runs%20in-your%20browser-15803D)
![Licence: MIT](https://img.shields.io/badge/licence-MIT-475569)

---

## Why use it

| Problem | How the toolkit helps |
|---|---|
| Every cloud names the same thing differently | Side-by-side comparisons of services, permissions and CLI commands across Azure, AWS and Google Cloud |
| Network maths is easy to get wrong | Calculators for IP ranges, subnets and overlaps, plus a full address planner |
| Insecure templates reach production | A security check that scans Bicep, Terraform and ARM templates against 44 rules before you deploy |
| Starting from a blank file is slow | Generators for Terraform, Bicep, Kubernetes, CI/CD pipelines and firewall rules |
| Sensitive details can't be pasted into online tools | Everything runs locally in your browser. Nothing is uploaded or stored, and there is no sign-up |

**Built for** beginners learning the cloud, students preparing for Azure, AWS or Google Cloud certifications, and engineers who want quick, correct answers.

---

## What's inside

### 🔒 Security check
Paste, upload or drag in a **Bicep, Terraform or ARM** template and get a report scored out of 100. Each issue explains why it matters and shows the exact fix. Filter by severity, copy a summary or download the report as JSON.

The 44 rules cover naming, tagging, storage security, Key Vault, networking, identity and access, encryption, monitoring, compute, Kubernetes, IaC quality, Terraform and Bicep. They are mapped to the **CIS Microsoft Azure Foundations Benchmark** and Microsoft Cloud Adoption Framework guidance.

### 🔁 Multi-Cloud
- **Cloud Service Mapper:** equivalent services across all three clouds, colour coded and filterable
- **IAM Concepts Across Clouds:** roles, policies and service accounts compared
- **CLI Command Cheat Sheet:** matching `az`, `aws` and `gcloud` commands for common tasks
- **Cloud Resource Naming:** names that follow each provider's conventions
- **VM / Instance Type Advisor** *(estimate)*

### 🌐 Networking
- **CIDR Calculator:** address range, mask and usable hosts after cloud reservations
- **Subnet Splitter:** divide a network into equal subnets
- **CIDR Overlap Detector:** catch clashes before peering or VPN
- **IP in Subnet Check**
- **VPC / VNet Subnet Planner:** hub-spoke, multi-tier and shared VPC layouts
- **Firewall Rule Builder:** NSG, Security Group or GCP firewall rules as Bicep, Terraform or CLI

### 🧱 Infrastructure as Code
- **Terraform Module Scaffold:** complete `main.tf`, `variables.tf` and `outputs.tf`
- **Terraform Remote Backend:** state in Azure Blob, S3 or Cloud Storage
- **CI/CD Pipeline Generator:** GitHub Actions or Azure Pipelines with OIDC, so no stored secrets
- **Bicep Module Scaffold** and **Bicep Parameters File**

### 📦 Kubernetes
- **Deployment Manifest Generator:** limits, probes and security context included
- **Managed K8s Node Pool Advisor:** AKS, EKS and GKE *(estimate)*
- **Helm Chart Scaffold**

### 💷 Cost
- **Reserved vs On-Demand Savings** *(estimate)*
- **Budget Alert Advisor:** thresholds plus the code to create them
- **Chargeback Report Builder:** cost split by team, ready for finance

### 📚 Quick reference
Azure regions, common network ports and Azure service limits.

> Tools marked *(estimate)* use typical sizes and prices, last checked November 2026. Always confirm with the official [Azure](https://azure.microsoft.com/pricing/calculator/), [AWS](https://calculator.aws/) or [Google Cloud](https://cloud.google.com/products/calculator) pricing calculators.

---

## How to use it

1. Open **[technogramiq.github.io/cloud-engineering-toolkit](https://technogramiq.github.io/cloud-engineering-toolkit/)** on desktop or mobile.
2. Start with **Start here** to see how the three clouds compare, or pick a goal such as *Plan a network* or *Check code for security issues*.
3. Choose a category from the **Tools** menu, fill in a few fields and copy the result.

To use it offline, download `index.html` and open it in any modern browser. There is nothing to install.

---

## Privacy

All processing happens in your browser. Templates, IP ranges and other inputs never leave your device.

## Licence

Released under the [MIT Licence](LICENSE).

---

Created by **[Jane Ologhadien](https://technogramiq.github.io/)** · Cloud Infrastructure & Data Engineer · AWS Solutions Architect Associate · Microsoft Azure Administrator Associate
