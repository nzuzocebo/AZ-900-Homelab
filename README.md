# AZ-900 Cloud foundations Homelab
Hands-on Azure project demonstrating storage, networking, RBAC, and cost govarnance.
# AZ-900 Cloud Foundations Homelab

A hands-on Azure project demonstrating core AZ-900 concepts using Infrastructure as Code (Bicep) and Azure CLI.

## 🌐 Live Website
[View Live Static Website on Azure](https://staz900nw3cqxpic4qey.z11.web.core.windows.net/)

![Live Website Screenshot](SCREENSHOTS/Screenshot%202026-12-23%20213202.png)

## 📚 AZ-900 Domains Covered
| Azure Service / Feature | AZ-900 Domain |
|---|---|
| Azure Storage (Static Website) | Azure Architecture & Services |
| Bicep Infrastructure as Code | Azure Management & Governance |
| Resource Groups & Region (`southafricanorth`) | Azure Architecture & Services |

## 🏗️ What I Built
1. Created Resource Group `rg-az900-homelab` in `southafricanorth`.
2. Deployed a globally unique Storage Account (`staz900nw3cqxpic4qey`) using `bicep/main.bicep`.
3. Enabled Static Website hosting and uploaded `index.html` to the `$web` container.

## 🔍 What Broke & What I Learned
- **Azure CLI login prompt froze in VS Code terminal:** Resolved by confirming the default subscription and re-authenticating.
- **Bicep template error (`BCP063` & `BCP037`):** Parameter names are case-sensitive in Bicep (`environment` vs `Environment`), and static website configuration should be applied cleanly via Azure CLI (`az storage blob service-properties update`).
- **Uploading `index.html`:** Learned that `$web` container holds static website files and requires `--overwrite` when updating.

## 💰 Cost & Cleanup
All resources live in a single Resource Group. Delete everything after testing to avoid charges:
```powershell
az group delete --name rg-az900-homelab --yes --no-wait