# terraform-todoapp-infra

1. 📂 Root Directory README.md
Place this file in the main folder of your project.

```

# 🏗️ Modular Azure Infrastructure (Terraform)

This repository contains **Infrastructure as Code (IaC)** to deploy a secure, scalable Azure environment using Terraform. It follows the **DRY (Don't Repeat Yourself)** principle by utilizing reusable modules and separating environments.

## 📐 Architecture Overview
The project is designed to deploy a **Cloud-Native Stack**:
* **Compute:** Azure Kubernetes Service (AKS)
* **Container Registry:** Azure Container Registry (ACR)
* **Database:** Azure SQL (Server + Database)
* **Security:** Key Vault & Managed Identities
* **Network:** Public IPs & Resource Groups

## 📂 Repository Structure

```text
.
├── environments/               # 🌍 Environment Entry Points
│   ├── dev/                    # Development (State & Config)
│   │   ├── main.tf
│   │   └── provider.tf
│   └── prod/                   # Production (State & Config)
│
├── modules/                    # 🧩 Reusable Terraform Components
│   ├── azurerm_container_registry
│   ├── azurerm_key_vault
│   ├── azurerm_kubernetes_cluster
│   ├── azurerm_managed_identity
│   ├── azurerm_public_ip
│   ├── azurerm_resource_group
│   ├── azurerm_sql_database
│   └── azurerm_sql_server
│
└── README.md

```


🔐 Security Features
  Managed Identities: Used for seamless authentication between AKS and ACR.
  Key Vault: centralized secret management.
  State Isolation: Dev and Prod have separate state files to prevent accidental impact.

2. 🧩 Modules modules/README.md
Place this file inside the modules/ folder.

```

# 🧩 Terraform Modules Library

This directory contains standalone, reusable Terraform modules. These modules are "opinionated," meaning they come with pre-configured best practices (security, logging, naming conventions).

## 📋 Available Modules

### 🔹 Compute & Containers
| Module | Description |
| :--- | :--- |
| **`azurerm_kubernetes_cluster`** | Provisions a managed AKS cluster with default node pools. |
| **`azurerm_container_registry`** | Deploys an ACR for storing Docker images. |

### 🔹 Database & Storage
| Module | Description |
| :--- | :--- |
| **`azurerm_sql_server`** | Deploys a logical SQL Server instance. |
| **`azurerm_sql_database`** | Creates SQL Databases attached to the server. |

### 🔹 Security & Identity
| Module | Description |
| :--- | :--- |
| **`azurerm_key_vault`** | Securely stores secrets, keys, and certificates. |
| **`azurerm_managed_identity`** | User-Assigned Identities (e.g., for Kubelet identity). |

### 🔹 Core Networking
| Module | Description |
| :--- | :--- |
| **`azurerm_resource_group`** | Logical container for grouping related resources. |
| **`azurerm_public_ip`** | Static/Dynamic Public IPs (e.g., for Ingress Controllers). |

## 💻 Integration Example
*How these modules are connected in the Root `main.tf`:*

```hcl
# 1. Create Identity
module "identity" {
  source = "../../modules/azurerm_managed_identity"
  # ...
}

# 2. Create ACR
module "acr" {
  source = "../../modules/azurerm_container_registry"
  # ...
}

# 3. Grant Identity access to ACR (AcrPull) & Create AKS
module "aks" {
  source       = "../../modules/azurerm_kubernetes_cluster"
  identity_ids = [module.identity.id]
  # ...
}

---

### 3. 🌍 Environment Specific `environments/dev/README.md`
*Place this inside `environments/dev/` (and a similar one for prod).*

```markdown
# 🛠️ Development Environment (Dev)

This folder contains the configuration specifically for the **Development Environment**.

## 📝 Configuration
* **Region:** East US (Example)
* **Performance:** Standard Tiers (Cost-optimized)
* **State File:** Local or Remote (dev.tfstate)

## 📄 File Overview
* **`main.tf`**: The "Root Module" for Dev. It calls the modules from `../../modules/` and passes dev-specific variables (e.g., node_count = 1).
* **`provider.tf`**: Configures the Azure Provider and Backend.

## ⚠️ Important
* Do not manually edit resources in the Azure Portal; always use Terraform code here.
* Ensure you run `terraform destroy` if you are done testing to save costs.
```


👨‍💻 Author
  **Anmol Sharma**  
🔗 [LinkedIn](https://www.linkedin.com/in/anmol-sharma-7b3506246/)
