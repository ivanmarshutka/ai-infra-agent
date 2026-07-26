# Identity Foundation — Entra ID and Least Privilege

## Goal

Create a dedicated, non-human identity for your AI agent (`ai-infra-agent`), and assign it exactly two initial roles — Virtual Machine Contributor and Reader — scoped to a single resource group. Then prove it can authenticate, and prove it can't do anything beyond those two roles. Key Vault access gets added as a third role in Part 2, once the vault exists.

## 1. Register the application in Entra ID

<img width="925" height="525" alt="1 png" src="https://github.com/user-attachments/assets/d5a6ba14-49fd-487e-9eed-d6ddae0ccf72" />

Azure Portal → Microsoft Entra ID → App registrations → New registration

- Name it something identifiable, e.g. `ai-infra-agent`
- Single tenant (you don't need multi-tenant for this)
- No redirect URI needed — this is a service-to-service (client credentials) app, not a user-facing one

## 2. Create a client secret (or certificate)

<img width="1598" height="741" alt="2" src="https://github.com/user-attachments/assets/7de78b22-bd81-4789-b1d5-dc60aee55be3" />

In the app registration → Certificates & secrets → New client secret

Copy the secret value immediately (shown once). It goes into `.env` for local use — never hardcoded in code, never committed to Git.

Note down: **Application (client) ID**, **Directory (tenant) ID**, and the **secret value**.

## 3. Create the Service Principal

<img width="934" height="427" alt="3" src="https://github.com/user-attachments/assets/18f64d0e-ce06-4701-93cc-e3c7a23f2a72" />

This happens automatically when you register the app, but confirm it: Entra ID → Enterprise applications → search your app name → it should appear there.

This is the actual identity Azure RBAC will assign roles to.

## 4. Create the resource group + VM, then assign least-privilege roles

### 4a. Create the resource group and VM

Scripting should be done at portal.azure.com. You'll need a free account or pay-as-you-go subscription.

<img width="1918" height="984" alt="4" src="https://github.com/user-attachments/assets/c96f34e7-2468-436e-8885-7047764ab25f" />

```bash
az vm create \
  --resource-group rg-ai-agent-lab \
  --name WEB01 \
  --location eastus \
  --image Ubuntu2204 \
  --size Standard_D2ls_v7 \
  --admin-username azureuser \
  --admin-password '<USE_STRONG_PASSWORD>'
```

You can stop/deallocate `WEB01` when you're not actively testing, to save cost (about $80+/month for `Standard_D2ls_v7`):

```bash
az vm deallocate --resource-group rg-ai-agent-lab --name WEB01
```

Verify it is deallocated:

```bash
az vm get-instance-view \
  --resource-group rg-ai-agent-lab \
  --name WEB01 \
  --query "instanceView.statuses[1].displayStatus" -o tsv
```

<img width="1911" height="983" alt="4a" src="https://github.com/user-attachments/assets/dd4d8e7d-7673-4cb8-ab7f-3bd7ff38728f" />

### 4b. Assign roles — scoped to the resource group, not the subscription

| Role | Scope | Status |
|---|---|---|
| Virtual Machine Contributor | `rg-ai-agent-lab` | assign now |
| Reader | `rg-ai-agent-lab` | assign now |
| Key Vault Secrets User | Key Vault (once created) | deferred to Part 2 |

Via CLI (get your service principal's object ID first):

```bash
# get the service principal object ID
az ad sp list --display-name "ai-infra-agent" --query "[0].id" -o tsv

# get the subscription ID for the "--scope /subscriptions/" line
az account show --query id --output tsv

# assign roles at resource-group scope
az role assignment create \
  --assignee <SERVICE_PRINCIPAL_OBJECT_ID> \
  --role "Virtual Machine Contributor" \
  --scope /subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-ai-agent-lab

az role assignment create \
  --assignee <SERVICE_PRINCIPAL_OBJECT_ID> \
  --role "Reader" \
  --scope /subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-ai-agent-lab
```

Or via portal: Resource Group `rg-ai-agent-lab` → Access control (IAM) → Add role assignment → pick role → assign to `ai-infra-agent`.

<img width="1919" height="986" alt="4b" src="https://github.com/user-attachments/assets/cfd85433-a397-48a5-8282-84a47f7f25ca" />

### 4c. Note for later

Key Vault Secrets User role gets added in Part 2, scoped to the vault itself — nothing to do here yet.

## 5. Explicitly verify what it can't do

This is the step almost everyone skips, and it's the part that makes your portfolio piece credible. Try (and expect to fail):

- Deleting a resource
- Modifying IAM/role assignments
- Accessing a different resource group
- Reading Key Vault secrets (should fail until granted in Part 2)

**Log in as the Service Principal.**

First, grab your Service Principal's App ID (`--assignee`) and its Client Secret (password). Run this command in Cloud Shell to switch authentication contexts:

```bash
az login --service-principal \
  -u <CLIENT_ID> \
  -p <CLIENT_SECRET> \
  --tenant <TENANT_ID>
```

(If you need your Tenant ID: `az account show --query tenantId -o tsv` before logging into the SP.)

Once logged in, verify you're active as the SP:

```bash
az account show
```

**Run the 4 prohibited actions (expect failures).** Because this SP only has Virtual Machine Contributor and Reader scoped to `rg-ai-agent-lab`, every command below must throw an `AuthorizationFailed` (403) error.

**Prohibited Action 1 — Delete the Resource Group**

```bash
az group delete --name rg-ai-agent-lab --yes
```
Expected: `AuthorizationFailed` — VM Contributor can manage VMs inside the resource group, but cannot delete the resource group itself.

**Prohibited Action 2 — Modify IAM / Role Assignments**

```bash
az role assignment create \
  --assignee <CLIENT_ID> \
  --role "Reader" \
  --scope /subscriptions/$(az account show --query id -o tsv)/resourceGroups/rg-ai-agent-lab
```
Expected: `AuthorizationFailed` — writing role assignments requires `Microsoft.Authorization/roleAssignments/write`, which neither assigned role includes.

**Prohibited Action 3 — Access a Different Resource Group**

```bash
az resource list --resource-group NetworkWatcherRG
```
Expected: empty list or `AuthorizationFailed` — scope is locked to `rg-ai-agent-lab`.

**Prohibited Action 4 — Read a Key Vault Secret**

```bash
az keyvault secret show --vault-name <YOUR-KEYVAULT-NAME> --name "MySecret"
```
Expected: `Forbidden` — control-plane VM management doesn't grant data-plane Key Vault access without an explicit role like Key Vault Secrets User.

**Switch back to your personal admin account** when done:

```bash
az login
```

You'll be prompted to open `https://login.microsoft.com/device` in a browser and enter a code to authenticate.

<img width="1918" height="906" alt="5" src="https://github.com/user-attachments/assets/14cedeb1-d45e-47ba-947e-c71aa53d87cf" />

> **Verified least-privilege RBAC boundaries:** Service Principal successfully restricted from administrative operations (IAM write, Resource Group deletion, cross-scope access, and Key Vault data plane access).

## 6. Write the token acquisition Python script using azure-identity

### 6a — Set up the Python environment

```bash
mkdir ai-infra-agent && cd ai-infra-agent
python3 -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install azure-identity
```

`azure-identity` is Microsoft's official auth library — it handles token acquisition, refresh, and caching so you're not reinventing OAuth by hand.

### 6b — Don't hardcode the secret

Create a `.env` file (and add it to `.gitignore` immediately, before you write any code):

```
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

```bash
echo ".env" >> .gitignore
pip install python-dotenv
```

### 6c — The script (`get_token.py`)

```python
import os
from dotenv import load_dotenv
from azure.identity import ClientSecretCredential

load_dotenv()

credential = ClientSecretCredential(
    tenant_id=os.environ["AZURE_TENANT_ID"],
    client_id=os.environ["AZURE_CLIENT_ID"],
    client_secret=os.environ["AZURE_CLIENT_SECRET"],
)

token = credential.get_token("https://management.azure.com/.default")

print("Token acquired successfully.")
print("Expires on (unix timestamp):", token.expires_on)
print("Token preview:", token.token[:20] + "...")
```

Run it and confirm you get a token back. That's your "identity exists and works" checkpoint.

<img width="1916" height="906" alt="6" src="https://github.com/user-attachments/assets/6b7a77cd-d830-4c7b-bd07-3246c7566e9b" />

## 7. Wrapping Up

We built the foundation everything else in the series depends on: a dedicated, non-human identity for the AI agent instead of a shared or overly-broad credential.

**Completed:**

- Registered an application in Entra ID with its own client secret and service principal — no user account, no shared login.
- Stood up the lab environment: a resource group and a Linux VM (`WEB01`) for the identity to eventually operate on.
- Assigned exactly two roles — Virtual Machine Contributor and Reader — scoped tightly to the resource group, not the subscription.
- Wrote a working token-acquisition script using `azure-identity`, confirming the identity can authenticate end-to-end.
- Proved the boundary from the outside: logged in as the service principal and ran four actions it should not be able to do — delete the resource group, write a new role assignment, read outside its scope, read Key Vault secrets. All four failed with `AuthorizationFailed`, confirmed live rather than assumed.

The result is an identity that's verified to do exactly what it's supposed to, and nothing more — which is the whole point of least privilege.

**Next up — Part 2: Secrets Vault — Locking Down Credentials for a Least-Privilege Identity.**
