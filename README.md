# Lab 03: Modernizing to PaaS & Securing Secrets

## Overview

In this lab I set up a cloud database and a secure place to keep its password. Then I let my web server get that password on its own, so the password is never written in code or saved on the server.

**Tools used:** Microsoft Azure, Azure SQL Database, Azure Key Vault, Managed Identity, Azure Monitor, Azure CLI (Command-Line Interface)

---

## Architecture

![Lab 03 Architecture](./architecture-diagram.png)

**How it works in three steps:**

1. **The web server proves who it is.** `vm-web-01` has a Managed Identity, a built-in Azure identity that works like an ID badge, so the server never needs a password to sign in.
2. **It gets the password from Key Vault.** Key Vault is a secure locker for passwords. The server is only allowed to *read* the password, not change or delete it.
3. **It logs into the database.** The server uses that password to connect to `sqldb-app`.

---

## What I Built

- **Azure SQL Database** (`sqldb-app`): a database that Microsoft manages for me, including updates and backups. This is PaaS (Platform as a Service).
- **SQL server** (`sql-server-jassiel`): the container that holds the database's login and firewall settings
- **Azure Key Vault** (`kv-lab03-jassiel`): where the database password is stored, as a secret called `SqlAdminPassword`
- **Managed Identity on `vm-web-01`**: lets the web server sign in to Azure without a password
- **Access permission:** the web server was given the **Key Vault Secrets User** role, which allows it to read secrets and nothing else

All new resources are in the resource group `rg-lab03-jassiel`.

---

## Steps I Took

### Step 1: Create the Database

- Created `sqldb-app` on a new server, `sql-server-jassiel`
- Picked the **Basic** tier, the lowest-cost option, at about $5 a month
- Set **Workload environment** to **Development** to keep costs low
- Allowed **Azure services** and **my own IP (Internet Protocol) address** through the firewall

### Step 2: Create the Key Vault

- Created `kv-lab03-jassiel` on the **Standard** tier
- Kept **Azure RBAC (Role-Based Access Control)** as the permission model, so access is given through roles
- Gave myself the **Key Vault Administrator** role so I could add secrets

### Step 3: Save the Password

- Added a secret named `SqlAdminPassword` with the database password as its value
- After you save a secret, Key Vault hides its value, so nobody can just look at it

### Step 4: Give the Web Server an Identity

- On `vm-web-01`, turned on the **System-assigned Managed Identity**
- On the Key Vault, gave that identity the **Key Vault Secrets User** role
- This follows **least privilege**: the server gets only the access it needs

### Step 5: Check the Database with Azure Monitor

- Opened **Monitoring > Metrics** on `sqldb-app`
- The chart showed the database was online and being monitored

---

## Testing the Connection

I connected to the web server and had it pull the password from Key Vault and log into the database.

**1. Connect to the web server from my PC**

```powershell
ssh -i key-lab02.pem azureuser@<VM-PUBLIC-IP>
```

**2. Sign in to Azure as the web server (no password needed)**

```bash
az login --identity --allow-no-subscriptions
```

**3. Get the password from Key Vault (it is never shown on screen)**

```bash
PASS=$(az keyvault secret show --vault-name kv-lab03-jassiel -n SqlAdminPassword --query value -o tsv)
```

**4. Log into the database**

```bash
sqlcmd -S sql-server-jassiel.database.windows.net -d sqldb-app -U sqladmin -P "$PASS"
```

**5. Confirm which database I'm in**

```sql
SELECT DB_NAME();
GO
```

**Result:**

```
sqldb-app

(1 rows affected)
```

It worked. I never typed the database password: the server got it from Key Vault by itself.

---

## Problems I Ran Into

**1. Azure wouldn't let me create the SQL server in East US.**
That region was full for new SQL servers. I picked a different US region, and the web server could still connect to it.

**2. The pricing options wouldn't load.**
This was caused by the same region problem. Switching regions fixed it.

**3. SSH said "Permission denied (publickey)."**
My command didn't include the key file. Adding `-i key-lab02.pem` fixed it.

**4. The `sqlcmd` tool wouldn't install.**
That package isn't available for my server's Ubuntu version (24.04), so I installed Microsoft's `mssql-tools18` package instead:

```bash
sudo ACCEPT_EULA=Y apt install -y mssql-tools18
```

**5. My first connection commands were long and confusing.**
I switched to the Azure CLI commands shown above, which do the same thing in a few short lines.

---

## What I Learned

- **Never put passwords in code.** Keep them in Key Vault and have the app fetch them.
- **Managed Identity removes the need for passwords** when one Azure service talks to another.
- **Least privilege matters.** I had full access to the Key Vault; the web server could only read secrets.
- **Managed services (PaaS) save time.** Azure handles database updates and backups.


---

## What I Would Do Differently

- **Turn on Microsoft Defender for SQL in production.** I skipped it in this lab to avoid extra cost. In a real environment I would enable it for added security, because it scans the database for weaknesses and alerts on suspicious activity.

---

## Video Walkthrough

[Watch the Loom walkthrough](LOOM-LINK-HERE)

---

**Author:** Jassiel Alvarez
[LinkedIn](https://www.linkedin.com/in/jassielalvarez/)  |  [GitHub](https://github.com/JassielAlvarezLabs)
