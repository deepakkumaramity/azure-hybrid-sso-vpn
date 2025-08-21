# Hybrid Cloud SSO Hub: Azure + On‑Prem VPN
**Watermark:** © Deepak Kumar

A realistic, end‑to‑end enterprise scenario that connects an on‑prem network to Azure via Site‑to‑Site VPN, deploys a secure hub‑and‑spoke network, and ships a sample web app with Azure Entra ID (Azure AD) SSO. Infra-as-Code with Terraform.

## Architecture
- On‑Prem (simulated): pfSense/StrongSwan
- Azure Hub VNet: VPN Gateway, (optional) Azure Firewall, Bastion, Log Analytics
- Spoke VNet: App subnet + Private DNS, NSGs
- Identity: Azure Entra ID (OIDC via MSAL)

## Repo Layout
```
azure-hybrid-sso-vpn/
├─ infra/      # Terraform IaC
├─ onprem/     # pfSense/StrongSwan config
├─ app/        # Node.js + Express + MSAL SSO sample
├─ scripts/    # App registration + demo helpers
└─ docs/       # Diagrams & runbook
```
© Deepak Kumar

## Quickstart
```bash
# 1) Infra (Terraform)
cd infra
terraform init
terraform apply -var-file=terraform.tfvars

# 2) Entra ID App Registration (PowerShell, Graph SDK required)
# Connect-MgGraph -Scopes "Application.ReadWrite.All"
../scripts/create-app-registration.ps1 -DisplayName "DK-Hybrid-SSO-App" -ReplyUrl "https://localhost:3000/redirect"

# 3) App
cd ../app
cp .env.example .env
# Fill TENANT_ID, CLIENT_ID, CLIENT_SECRET
npm i
npm start
```

## Demo Script (5–7 min)
1. Show Azure RG and resources.
2. Verify VPN **Connected** and effective routes.
3. Bastion/SSH into app VM and curl internal endpoint.
4. SSO login flow (OIDC + MSAL).
5. Show Log Analytics query.

## Notes
- Use `VpnGw1` for costs; stop VMs when idle.
- Tighten NSGs (deny by default).
- Prefer Private Endpoints for PaaS.
- Cleanup: `terraform destroy`.
© Deepak Kumar