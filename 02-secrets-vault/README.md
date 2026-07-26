# Secrets Vault — Locking Down Credentials for a Least-Privilege Identity

## Goal

Create a Key Vault to store the VM's credentials securely, and grant read access to exactly one identity: `ai-infra-agent`. Harden the vault (soft delete, purge protection, logging), then prove nothing else — not even your admin account — can read from it.

## 1. Create the Key Vault

Register the Key Vault resource provider:

```bash
az provider register --namespace Microsoft.KeyVault
```

This can take a minute or two. Check registration status:

```bash
az provider show --namespace Microsoft.KeyVault --query "registrationState" -o tsv
```

Wait until it shows `Registered` (it'll say `Registering` at first — just re-run the check command every 15–20 seconds).

Once it shows `Registered`, create the vault:

```bash
az keyvault create \
  --name <VAULT-NAME> \
  --resource-group rg-ai-agent-lab \
  --location eastus \
  --enable-rbac-authorization true
```

<img width="1914" height="986" alt="1" src="https://github.com/user-attachments/assets/ccf53ea1-f8f9-43a4-99db-bcda653dd07f" />

## 2. Confirm hardening settings

Soft delete and purge protection are on by default for new vaults, but verify:

```bash
az keyvault show --name <VAULT-NAME> --query "properties.{softDelete:enableSoftDelete, purgeProtection:enablePurgeProtection}"
```

If purge protection shows `false`, enable it (it's a one-way switch — can't be turned off once on):

```bash
az keyvault update --name <VAULT-NAME> --enable-purge-protection true
```

Secret versioning is automatic — every update to a secret creates a new version rather than overwriting.

## 3. Store the VM credentials as secrets

Even the vault's creator needs an explicit data-plane role once RBAC authorization is enabled — owning the vault and being able to read/write secrets in it are separate permissions. Grant yourself Key Vault Secrets Officer first:

```bash
az role assignment create \
  --assignee $(az ad signed-in-user show --query id -o tsv) \
  --role "Key Vault Secrets Officer" \
  --scope /subscriptions/$(az account show --query id -o tsv)/resourceGroups/rg-ai-agent-lab/providers/Microsoft.KeyVault/vaults/<VAULT-NAME>
```

Then store the credentials:

```bash
az keyvault secret set --vault-name <VAULT-NAME> --name "vm-admin-username" --value "azureuser"
az keyvault secret set --vault-name <VAULT-NAME> --name "vm-admin-password" --value "<VM-PASSWORD>"
```

## 4. Grant `ai-infra-agent` read access — and only read access

```bash
az role assignment create \
  --assignee <SP_OBJECT_ID> \
  --role "Key Vault Secrets User" \
  --scope /subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-ai-agent-lab/providers/Microsoft.KeyVault/vaults/<VAULT-NAME>
```

`Key Vault Secrets User` is deliberately read-only on secret values — it can't create, delete, or manage the vault itself.

<img width="1687" height="500" alt="2" src="https://github.com/user-attachments/assets/70d84fe6-281e-4624-b05a-c47c80c9ac8f" />

## 5. Enable diagnostic logging

Diagnostic logging turns Key Vault's access events — every secret read, write, and permission check — into a permanent, queryable audit trail in Log Analytics. Without it, the boundary tests in this project only prove access control once, in the moment; with it, every future access (allowed or denied) is recorded automatically.

Create the Log Analytics workspace first (this can take a few minutes):

```bash
az monitor log-analytics workspace create \
  --resource-group rg-ai-agent-lab \
  --workspace-name law-ai-agent-lab
```

<img width="1214" height="648" alt="3" src="https://github.com/user-attachments/assets/628e2154-6dbe-417d-8e33-480271f06f96" />

Workspace names must be unique within the resource group (not globally).

Get its resource ID (needed for the diagnostic settings command):

```bash
az monitor log-analytics workspace show \
  --resource-group rg-ai-agent-lab \
  --workspace-name law-ai-agent-lab \
  --query id -o tsv
```

Register `Microsoft.Insights` — the resource provider that powers Azure's diagnostic settings and monitoring, and routes Key Vault's audit events into Log Analytics:

```bash
az provider register --namespace Microsoft.Insights
```

Now enable diagnostic logging on the vault:

```bash
az monitor diagnostic-settings create \
  --name kv-audit-logs \
  --resource /subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-ai-agent-lab/providers/Microsoft.KeyVault/vaults/<VAULT-NAME> \
  --logs '[{"category":"AuditEvent","enabled":true}]' \
  --workspace <LOG-ANALYTICS-WORKSPACE-ID>
```

<img width="1555" height="485" alt="4" src="https://github.com/user-attachments/assets/8c2b29d4-b1f1-4419-b224-dcde354a6f52" />

## 6. Verify who has access to the secret

The vault should trust exactly two identities: your admin account and the service principal. Confirm by querying RBAC role assignments directly:

```bash
az role assignment list \
  --scope /subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-ai-agent-lab/providers/Microsoft.KeyVault/vaults/<VAULT-NAME> \
  --query "[].{Principal:principalName, Role:roleDefinitionName, Type:principalType}" \
  -o table
```

<img width="1047" height="210" alt="5" src="https://github.com/user-attachments/assets/26e67424-7a37-403d-a36e-81c4037f9114" />

## 7. Retrieve the secret programmatically

This is the checkpoint that proves the full chain works end-to-end: identity → token → vault → secret, entirely through code, with no hardcoded credentials anywhere.

### 7a — Install the Key Vault SDK

```bash
pip install azure-keyvault-secrets
```

### 7b — Add the vault name to `.env`

```bash
echo "AZURE_VAULT_NAME=<VAULT-NAME>" >> .env
```

### 7c — Write the script (`get_secret.py`)

```python
import os
from dotenv import load_dotenv
from azure.identity import ClientSecretCredential
from azure.keyvault.secrets import SecretClient

load_dotenv()

credential = ClientSecretCredential(
    tenant_id=os.environ["AZURE_TENANT_ID"],
    client_id=os.environ["AZURE_CLIENT_ID"],
    client_secret=os.environ["AZURE_CLIENT_SECRET"],
)

vault_url = f"https://{os.environ['AZURE_VAULT_NAME']}.vault.azure.net"
client = SecretClient(vault_url=vault_url, credential=credential)

secret = client.get_secret("vm-admin-password")
print("Secret retrieved. Value starts with:", secret.value[:2] + "***")
```

### 7d — Run it

```bash
python get_secret.py
```

Expected output:
```
Secret retrieved. Value starts with: My***
```

<img width="579" height="409" alt="6" src="https://github.com/user-attachments/assets/b0dee747-7d49-4d4d-b351-eb1030b8da23" />

This confirms every piece of the chain connects: the script authenticates as `ai-infra-agent`, requests a token from Entra ID, presents it to Key Vault, and Key Vault — checking the `Key Vault Secrets User` role — hands back the secret. None of the actual secret values ever appear as literal text in the code.

## 8. Wrapping Up

We gave the AI agent's identity somewhere real to pull credentials from, instead of a `.env` file or hardcoded values.

**Completed:**

- Created an Azure Key Vault, hardened with soft delete, purge protection, and diagnostic logging to Log Analytics.
- Stored the VM's admin credentials as secrets, versioned and access-controlled from the start.
- Granted `ai-infra-agent` exactly one role — Key Vault Secrets User — scoped to the vault itself, nothing broader.
- Verified RBAC directly: queried the vault's role assignments and confirmed only two identities are trusted — the admin account that seeded the secrets, and the service principal that reads them.
- Retrieved a secret programmatically, proving the full chain end-to-end: identity → token → vault → secret, with no credentials ever hardcoded in code.

The vault now holds what the AI agent needs to operate on a VM — and only the AI agent's identity, plus the account that set it up, can reach it.

**Next up — Part 3: Service Principal Authentication — Connecting to the VM with a Vault-Retrieved Secret.**
