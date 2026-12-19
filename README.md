# Lab 03: Modernizing to PaaS & Securing Secrets

**Platform:** Microsoft Azure  |  **Focus:** PaaS (Platform as a Service) migration, secrets management, identity-based access  |  **Difficulty:** Intermediate

In this lab I refactored the 2-tier application from Lab 02. I removed the self-managed database VM (Virtual Machine) and replaced it with a fully managed Azure SQL Database. I then secured the database password in Azure Key Vault and gave the web server a Managed Identity so it can retrieve that password at runtime. No credentials are hardcoded in code or stored on the server.

This README walks through what I built, why each decision was made, the problems I ran into, and how I solved them.

---

## Architecture

![Lab 03 Architecture](./architecture-diagram.svg)

### How the flow works

1. **Identity:** `vm-web-01` uses its system-assigned Managed Identity to get an access token from Microsoft Entra ID. No password is involved.
2. **Secret retrieval:** The VM presents that token to Azure Key Vault (`kv-lab03-jassiel`) and reads the `SqlAdminPassword` secret. The **Key Vault Secrets User** role allows this.
3. **Database connection:** The VM uses the retrieved password to log into `sqldb-app` on the Azure SQL logical server with `sqlcmd`.

The database password is stored in exactly one place: Key Vault.

---

## What I Built

| Resource | Name | Purpose |
|---|---|---|
| Resource Group | `rg-lab03-jassiel` | Container for all Lab 03 PaaS resources |
| Azure SQL logical server | `sql-server-jassiel` | Holds the admin login, firewall rules, and region settings |
| Azure SQL Database | `sqldb-app` | Fully managed relational database (Basic, DTU-based tier) |
| Azure Key Vault | `kv-lab03-jassiel` | Stores the SQL admin password as a secret (Standard tier, Azure RBAC) |
| Key Vault secret | `SqlAdminPassword` | The database admin password |
| Managed Identity | System-assigned on `vm-web-01` | Lets the VM authenticate to Azure without credentials |
| Role assignment | Key Vault Secrets User | Read-only access to secret values for the VM |
| Decommissioned | `vm-db-01` + OS disk + NIC | Old self-managed database VM from Lab 02 |

---

## IaaS vs. PaaS: Why This Migration Matters

In Lab 02 the database ran on a VM, which is IaaS (Infrastructure as a Service). That meant I was responsible for OS (Operating System) patching, backups, and availability.

Azure SQL Database is PaaS. Microsoft manages the underlying server, OS, patching, and backups, so I only manage the database itself. This "lift and modernize" pattern is a common real-world step in cloud migrations: same function, less operational overhead.

---

## Walkthrough

### Phase 1: Decommission the Old Database VM

In `rg-lab02-jassiel` I deleted three resources tied to the old database server:

- `vm-db-01` (the virtual machine)
- Its OS disk
- Its NIC (Network Interface Card)

I deleted them instead of stopping the VM because a stopped VM still incurs charges for its managed disk and reserved IP (Internet Protocol) address. `vm-web-01` and the resource group were left untouched.

### Phase 2: Deploy Azure SQL Database (PaaS)

Key configuration decisions:

| Setting | Value | Reason |
|---|---|---|
| Database name | `sqldb-app` | Referenced by name in later phases |
| Server | `sql-server-jassiel` (new) | Logical container for login, firewall, and region |
| Authentication | SQL authentication | Username and password login, which is the credential stored in Key Vault |
| Admin login | `sqladmin` | |
| Workload environment | Development | Production defaults to a much more expensive tier |
| Compute + storage | DTU-based, **Basic** | Lowest-cost standard tier, 5 DTUs (Database Transaction Units) |
| Backup redundancy | LRS (Locally-Redundant Storage) | Lowest cost and sufficient for a lab |
| Connectivity | Public endpoint | Reachable by Azure services and my admin IP |
| Allow Azure services | Yes | Lets `vm-web-01` reach the server |
| Minimum TLS (Transport Layer Security) | 1.2 | |
| Microsoft Defender for SQL | Not now | Avoids extra cost in a lab |

Note: The free offer banner has to be removed before configuring compute. While it is applied, the DTU-based Basic tier isn't available.

### Phase 3: Deploy Azure Key Vault

- **Name:** `kv-lab03-jassiel`
- **Pricing tier:** Standard. It covers secrets, keys, and certificates; Premium adds HSM (Hardware Security Module) support, which this lab doesn't need.
- **Permission model:** Azure RBAC (Role-Based Access Control), which is the portal's recommended default
- **Soft-delete:** enabled (enforced by Azure), 90-day retention
- **Purge protection:** disabled, so the vault can be fully deleted during lab cleanup

With RBAC, nobody has data access by default, not even the creator. I assigned myself **Key Vault Administrator** so I could create secrets.

### Phase 4: Store the SQL Password as a Secret

I created the secret `SqlAdminPassword` with the SQL admin password as its value. After the secret is stored, Key Vault only shows its metadata in the portal. The value is never displayed.

### Phase 5: Enable Managed Identity and Grant Key Vault Access

**Part A:** On `vm-web-01`, I turned on the **system-assigned** Managed Identity. Azure registered the identity in Microsoft Entra ID and generated an Object (principal) ID.

**Part B:** On `kv-lab03-jassiel`, I assigned the **Key Vault Secrets User** role to that identity:

| Field | Value |
|---|---|
| Role | Key Vault Secrets User |
| Scope | `kv-lab03-jassiel` |
| Member | `vm-web-01` (Managed identity, Virtual machine) |

This applies least privilege. I hold **Key Vault Administrator** because I manage the vault's contents, while the VM only gets **read** access to secret values, which is all it needs at runtime.

### Phase 6: Validate with Azure Monitor

On the `sqldb-app` database resource (not the logical server), I opened **Monitoring > Metrics** and charted database utilization. That confirmed the database was online and sending telemetry to Azure Monitor. The DTU percentage metric did not appear in the first group of the metric list, so searching the dropdown for "DTU" is the quickest way to find it.

---

## End-to-End Test: VM to Key Vault to Database

This is the proof that the architecture works. Everything below runs from my admin PC and then on `vm-web-01`.

**1. SSH (Secure Shell) into the web VM from PowerShell**

```powershell
ssh -i key-lab02.pem azureuser@<VM-PUBLIC-IP>
```

**2. Install the SQL command-line tools (one time)**

The VM runs Ubuntu 24.04, where Microsoft's newer `sqlcmd` package was not available, so I installed `mssql-tools18`:

```bash
curl -sSL -O https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt update
sudo ACCEPT_EULA=Y apt install -y mssql-tools18
echo 'export PATH="$PATH:/opt/mssql-tools18/bin"' >> ~/.bashrc && source ~/.bashrc
```

The Azure CLI (Command-Line Interface) was already installed on the VM.

**3. Sign in to Azure as the VM's Managed Identity**

```bash
az login --identity --allow-no-subscriptions
```

The output shows `"name": "systemAssignedIdentity"` and `"type": "servicePrincipal"`, which confirms the VM authenticated as itself with no password.

**4. Retrieve the password from Key Vault**

```bash
PASS=$(az keyvault secret show --vault-name kv-lab03-jassiel -n SqlAdminPassword --query value -o tsv)
```

The password goes into a shell variable and is never printed to the screen.

**5. Connect to the database**

```bash
sqlcmd -S sql-server-jassiel.database.windows.net -d sqldb-app -U sqladmin -P "$PASS"
```

```sql
SELECT DB_NAME();
GO
```

**Result:**

```
sqldb-app

(1 rows affected)
```

**6. Clean up the session**

```bash
EXIT
unset PASS
exit
```

I never typed the database password. The VM proved its identity, Key Vault released the secret, and the database accepted the connection.

---

## Challenges and How I Solved Them

| Issue | Root Cause | Resolution |
|---|---|---|
| "Your subscription does not have access to create a server in the selected region" | Regional capacity restrictions on Azure SQL in East US | Created the SQL logical server in an alternate US region. The VM stayed in East US and still connects across regions. |
| "Unable to retrieve the pricing configuration data for this region" | Same region restriction | Resolved by selecting a supported region |
| DTU percentage not visible in the Metrics dropdown | The metric is grouped further down the list | Search the metric list for "DTU" (CPU percentage is a valid fallback) |
| `Permission denied (publickey)` over SSH | The SSH command didn't point to the private key | Added `-i key-lab02.pem` |
| `Unable to locate package sqlcmd` | Package not published for Ubuntu 24.04 | Installed `mssql-tools18` and added it to the PATH |
| Long, error-prone REST (curl) commands | Calling the IMDS (Instance Metadata Service) token endpoint and the Key Vault REST API by hand | Switched to `az login --identity` plus `az keyvault secret show`, which do the same thing in two readable commands |

---

## Security Decisions

- **No hardcoded credentials:** The password exists only in Key Vault and is retrieved at runtime.
- **Least privilege:** The VM has read-only access to secret values and cannot create, update, or delete them.
- **Azure RBAC over vault access policies:** A consistent, auditable permission model across Azure services
- **Identity-based authentication:** The Managed Identity's credential is managed by Azure, so there's nothing to rotate or leak.
- **Lab vs. production trade-offs:** Key Vault access from "All networks" and the SQL public endpoint were acceptable for this lab. In production I would restrict both with Private Endpoints or selected networks, enable purge protection, and turn on Microsoft Defender for SQL.

---

## What I Would Do Differently

- **Confirm region availability first.** I'd check that Azure SQL can be created in my target region before building anything, so every resource lands in the same region. Same-region placement avoids extra latency and cross-region data transfer charges.
- **Go passwordless end to end.** In production I'd enable Microsoft Entra authentication on the SQL server and let the Managed Identity log into the database directly. That removes the SQL password entirely.

---

## Key Concepts

| Term | Definition |
|---|---|
| PaaS | Platform as a Service: the provider manages the underlying infrastructure |
| IaaS | Infrastructure as a Service: you manage the VM and everything on it |
| Azure SQL Database | Fully managed relational database service built on SQL Server |
| Azure Key Vault | Secure store for secrets, keys, and certificates |
| Managed Identity | An identity in Microsoft Entra ID that Azure assigns to a resource, with no password to manage |
| RBAC role assignment | Connects a **who** (identity), a **what** (role), and a **where** (scope) |
| Least privilege | Grant only the minimum permissions a task requires |
| DTU | Database Transaction Unit: a blended measure of CPU, memory, and I/O |
| Observability | Using metrics, logs, and traces to understand system health |

---

## Lab Completion Checklist

- [x] `vm-db-01`, its OS disk, and its NIC deleted from `rg-lab02-jassiel`
- [x] `vm-web-01` still running in `rg-lab02-jassiel`
- [x] `sqldb-app` deployed on the Basic tier in `rg-lab03-jassiel`
- [x] `kv-lab03-jassiel` deployed in `rg-lab03-jassiel`
- [x] Secret `SqlAdminPassword` created and enabled
- [x] System-assigned Managed Identity enabled on `vm-web-01`
- [x] `vm-web-01` assigned **Key Vault Secrets User** on the vault (Azure RBAC)
- [x] Azure Monitor Metrics chart confirmed for `sqldb-app`
- [x] End-to-end test passed: VM to Key Vault to `sqldb-app`

> Note: The original lab checklist mentions a Key Vault access policy with Get and List permissions. This lab uses Azure RBAC instead, and the **Key Vault Secrets User** role assignment provides the equivalent read access.

---

## Screenshots

| Step | Screenshot |
|---|---|
| SQL Database overview (Basic tier, Online) | ![SQL Database](./screenshots/01-sql-database.png) |
| Key Vault secret | ![Key Vault Secret](./screenshots/02-key-vault-secret.png) |
| Managed Identity enabled | ![Managed Identity](./screenshots/03-managed-identity.png) |
| Key Vault Secrets User role assignment | ![Role Assignment](./screenshots/04-role-assignment.png) |
| Azure Monitor Metrics | ![Metrics](./screenshots/05-metrics.png) |
| End-to-end test returning `sqldb-app` | ![Connection Test](./screenshots/06-connection-test.png) |

---

## Video Walkthrough

[Watch the Loom walkthrough](LOOM-LINK-HERE)

---

## Cleanup

To avoid ongoing charges, delete `rg-lab03-jassiel` after the walkthrough is recorded. That removes the SQL server, the database, and the Key Vault in one action. Keep `rg-lab02-jassiel` if it's a prerequisite for Lab 04.

---

**Author:** Jassiel Alvarez
[LinkedIn](https://www.linkedin.com/in/jassielalvarez/)  |  [GitHub](https://github.com/JassielAlvarezLabs)
