# 🛡️ Azure GRC Automation Platform

<img width="976" height="655" alt="Screenshot 2026-07-13 at 9 30 39 PM" src="https://github.com/user-attachments/assets/ffd93fe9-6ada-4b81-a9e7-89952b4a37c8" />

<img width="980" height="674" alt="Screenshot 2026-07-13 at 9 45 11 PM" src="https://github.com/user-attachments/assets/c022c924-c162-4880-b248-83628ddab30c" />


A serverless compliance automation tool that continuously audits Azure environments against security and governance frameworks (SOC 2, HIPAA, ISO 27001) and delivers findings directly to stakeholders — no dashboards, no manual review, no standing infrastructure to maintain.

Instead of security teams manually checking Azure Policy and Microsoft Defender for Cloud, this platform runs on a schedule (or on demand), aggregates non-compliant resources across both services, and emails a clean HTML report summarizing exactly what's out of compliance and how severe it is.

---

## ✨ Features

- **🕒 Automated Scheduled Audits:** Runs daily security evaluations using Azure Functions Timer Triggers.
- **⚡ On-Demand Scanning:** Trigger an instant audit via a secured HTTP endpoint whenever needed.
- **🏗️ 100% Infrastructure as Code (IaC):** Deploys the entire platform using pre-configured Bicep templates.
- **🔐 Zero-Credential Security:** Relies entirely on Azure Entra ID Managed Identities — no hardcoded passwords or API keys anywhere in the source code.
- **🛡️ Hardened Secrets Management:** Configuration settings and connection strings are isolated in Azure Key Vault.
- **📧 Clean Email Reports:** Formatted HTML compliance tables delivered via Azure Communication Services (ACS).
- **🔎 Multi-Service Aggregation:** Merges findings from both **Azure Policy** and **Microsoft Defender for Cloud** into a single report.

---

## 🛠️ Technologies Used

- **Cloud Infrastructure:** Microsoft Azure
- **Serverless Compute:** Azure Functions (Consumption Plan, Linux, Python 3.11)
- **Infrastructure as Code:** Azure Bicep & Azure CLI
- **Identity & Access Management:** Azure Entra ID (Managed Identities & Role-Based Access Control)
- **Security & Key Management:** Azure Key Vault, Azure Policy, and Microsoft Defender for Cloud
- **Messaging Service:** Azure Communication Services (ACS)
- **Runtime Environment:** Python 3.11
- **Developer Tools:** Azure SDK for Python (`azure-mgmt-policyinsights`, `azure-mgmt-security`, `azure-mgmt-resource`, `azure-identity`, `azure-keyvault-secrets`)

---

## 📐 System Architecture

High-level view of how the platform components interact within Azure:

```text
+-------------------+       +-----------------------+       +------------------------+
|                   |       |                       |       |                        |
|   Cron Timer /    +-----> |  Azure Function App   | <---+ |    Azure Key Vault     |
|   HTTP Request    |       |  (Python Serverless)  |     | |   (Secrets & Config)   |
|                   |       |                       |     | |                        |
+-------------------+       +-----------+-----------+       +------------------------+
                                        |
                                        v
                            +-----------------------+
                            |   Azure Entra ID      |
                            |  (Managed Identity)   |
                            +-----------+-----------+
                                        |
                  +---------------------+---------------------+
                  |                                           |
                  v                                           v
    +---------------------------+               +---------------------------+
    |       Azure Policy        |               | Microsoft Defender for    |
    |    (Compliance States)    |               | Cloud (Security Posture)  |
    +---------------------------+               +---------------------------+
                  |                                           |
                  +---------------------+---------------------+
                                        |
                                        v
                            +-----------------------+
                            | Azure Communication   |
                            | Services (ACS)        |
                            +-----------------------+
                                        |
                                        v
                               📬 Stakeholder Email
```

- **Frontend:** Headless automated service — no UI or manual configuration required.
- **Backend:** Azure Functions running a serverless Python worker.
- **Storage/State:** Azure Policy Insights and Microsoft Defender for Cloud serve as the dynamic sources of truth (the platform itself is stateless).
- **APIs:** Connects to Azure Resource Manager (ARM) via the Python SDK.
- **Notification Plane:** Sends HTML email reports via Azure Communication Services.

<img width="855" height="647" alt="Screenshot 2026-07-13 at 10 35 44 PM" src="https://github.com/user-attachments/assets/bb439cac-210b-48f6-8394-050499f3d011" />


---

## 🚀 How It Works

1. **Trigger:** The audit runs automatically on a scheduled timer, or on demand via a GET request to the HTTP endpoint.
2. **Authentication:** The Function App requests an access token using its system-assigned **Managed Identity** — no credentials are stored anywhere.
3. **Configuration Retrieval:** The app securely pulls the target email address and messaging configuration from **Azure Key Vault**.
4. **Scan:** The function queries the subscription via the Azure SDK for active Defender for Cloud recommendations and non-compliant Azure Policy states.
5. **Filter:** Findings are narrowed down to active, unhealthy/non-compliant violations only.
6. **Report:** An HTML compliance report is generated and emailed via Azure Communication Services.

---

## 🔒 Security Posture

Designed with the following security principles in mind:

- **Zero-Credential Boundaries:** System-Assigned Managed Identities eliminate the risk of credential leakage — there are no service principal secrets stored in the repository.
- **Principle of Least Privilege:** The identity is granted only subscription-level `Reader` and `Security Reader` roles. The app can read compliance telemetry but cannot write to or modify any resources.
- **Secrets Isolation:** All configuration parameters are locked in Azure Key Vault, with access restricted via Azure RBAC to the Function App's identity only.
- **Secure Endpoints:** The HTTP audit trigger requires a unique Function Key, preventing unauthenticated external access.
- **Encrypted Channels:** All outgoing traffic to Azure Resource Manager and Key Vault is enforced over TLS 1.2+.

<img width="1196" height="396" alt="Screenshot 2026-07-13 at 10 54 47 PM" src="https://github.com/user-attachments/assets/c2972f17-926d-49fb-b352-6709af327aee" />

---

## 💡 Key Design Decisions

- **Why Azure Functions?** Serverless compute means zero server management, zero patching overhead, and consumption-based billing — you only pay for the seconds the audit actually runs.
- **Why Azure Bicep?** Native, first-party integration with Azure without managing state files (unlike Terraform) or hand-writing ARM JSON.
- **Why Azure Communication Services (ACS)?** Keeps the entire notification flow inside the Azure boundary, which simplifies compliance and security approval for enterprise use.

---

## 📈 Scalability

- **Stateless Design:** The function app caches nothing locally, so it can scale up and down freely without risk of data collisions.
- **Horizontal Auto-scaling:** Scheduled audits run sequentially, but the HTTP endpoint can scale out to handle multiple parallel requests.
- **Management Plane Delegation:** Heavy compliance processing is offloaded to Azure's native backplanes (Policy & Defender), keeping the function app itself lightweight.

---

## 📂 Project Structure

```text
├── README.md                           # Project overview and setup guide
├── DOCUMENTATION.md                    # Detailed walkthrough of all features
├── azure_grc_platform/
│   ├── CLI_DEPLOYMENT_GUIDE.md         # CLI deployment guidelines
│   ├── infrastructure/                 # Infrastructure as Code
│   │   ├── main.bicep                  # Main resource templates
│   │   └── modules/
│   │       └── role_assignments.bicep  # RBAC mapping configs
│   ├── scripts/                        # Deployment helper scripts
│   │   └── deploy.sh                   # One-click deployment script
│   └── src/                            # Python function app source code
│       ├── function_app.py             # Main audit execution script
│       ├── host.json                   # Host configurations
│       └── requirements.txt            # Python dependencies
```

---

## ⚙️ Installation & Deployment

### Prerequisites
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
- [Azure Functions Core Tools](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local)
- Python 3.11+
- An Azure Subscription with **Owner** or **User Access Administrator** rights.

### Deployment Steps

1. **Log in to your Azure Account:**
```bash
   az login
   az account set --subscription "<YOUR_SUBSCRIPTION_ID>"
```

2. **Run the Automated Deployer:**
```bash
   cd azure_grc_platform
   chmod +x scripts/deploy.sh
   ./scripts/deploy.sh
```

3. **Configure Secrets:**
   Update your Key Vault with your destination email and communication service connection string:
```bash
   az keyvault secret set --vault-name <YOUR_KEY_VAULT_NAME> --name "soc2-audit-email-target" --value "your-email@domain.com"
   az keyvault secret set --vault-name <YOUR_KEY_VAULT_NAME> --name "email-connection-string" --value "<YOUR_ACS_CONNECTION_STRING>"
```

4. **Assign Access Roles:**
   Grant the required subscription-level read roles to the Function App's identity:
```bash
   az role assignment create --role "Reader" --assignee-object-id <FUNCTION_IDENTITY_ID> --assignee-principal-type "ServicePrincipal" --scope "/subscriptions/<SUBSCRIPTION_ID>"
   az role assignment create --role "Security Reader" --assignee-object-id <FUNCTION_IDENTITY_ID> --assignee-principal-type "ServicePrincipal" --scope "/subscriptions/<SUBSCRIPTION_ID>"
```

---

## 🚀 How to Run a Manual Test

The app runs on an automated daily schedule, but you can trigger it immediately to test it:

1. **Retrieve your API Key:**
```bash
   az functionapp function keys list --name <FUNCTION_APP_NAME> --resource-group rg-grc-platform-prod --function-name ManualAuditHttpTrigger
```

2. **Trigger the Endpoint:**
```bash
   curl -X GET "https://<FUNCTION_APP_NAME>.azurewebsites.net/api/audit?code=<FUNCTION_KEY>"
```

3. **Check your inbox** for the compliance report, listing every non-compliant resource found during the scan.

---

## 🔮 Future Roadmap

- **🌐 Multi-Cloud Audits:** Integrate AWS Security Hub and Google Cloud SCC into the same report.
- **🛠️ Self-Remediation Runbooks:** Add optional handlers to auto-fix simple violations (e.g. enabling HTTPS-only redirects on storage accounts).
- **💬 Slack & MS Teams Notifications:** Deliver compliance alerts to internal communication channels in real time.
- **📊 Interactive Dashboarding:** Attach historical compliance trend charts as PDF exports.

---

## 🏆 Key Skills Demonstrated

- **Cybersecurity & Hardening:** Passwordless authentication workflows, role isolation, and least-privilege access design.
- **Cloud Architecture:** Event-driven, serverless architecture optimized for scalability and zero idle cost.
- **Secure Software Development Life Cycle (SSDLC):** Separation of code and configuration using Key Vault and managed identities.
- **API Design:** Protected, triggerable HTTP endpoints.
- **Infrastructure as Code (IaC):** Declarative resource management with Azure Bicep.
- **Backend Engineering:** Integrating cloud management APIs with Python SDKs.
