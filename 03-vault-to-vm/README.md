# Article 3: From Vault to VM — Authenticating with a Service Principal's Secret

## Goal

Use the `ai-infra-agent` identity to pull the VM's credentials from Key Vault, then use those credentials to open a real remote session on `WEB01` — proving the vault isn't just storing secrets, but actually unlocking access to the VM.

Before starting, let's verify all the required resources are in place:

<img width="1915" height="638" alt="1" src="https://github.com/user-attachments/assets/7949e66a-2114-49f0-8bda-9338ef6871ef" />

<img width="1662" height="462" alt="2" src="https://github.com/user-attachments/assets/d53fb0c3-5b08-4bce-a89e-8132a62c0ddb" />


## 1. Confirm SSH Is Reachable on the VM

Azure Linux VMs have SSH (port 22) open by default when created via `az vm create`, but let's verify the network security group explicitly rather than assume it:

```bash
az network nsg list --resource-group rg-ai-agent-lab --query "[].name" -o tsv
```

Confirm (or open) port 22:

```bash
az vm open-port \
  --resource-group rg-ai-agent-lab \
  --name WEB01 \
  --port 22 \
  --priority 900
```

## 2. Verify SSH Access Is Live

`WEB01` was deallocated earlier to save cost. Start it back up:

```bash
az vm start --resource-group rg-ai-agent-lab --name WEB01
```

This takes a minute or two. Check status once it returns:

```bash
az vm get-instance-view \
  --resource-group rg-ai-agent-lab \
  --name WEB01 \
  --query "instanceView.statuses[1].displayStatus" -o tsv
```

Expected: `VM running`.

Once confirmed running, re-run the SSH check:

```bash
az vm run-command invoke \
  --resource-group rg-ai-agent-lab \
  --name WEB01 \
  --command-id RunShellScript \
  --scripts "systemctl status sshd"
```

## 3. Install the SSH client library

```bash
pip install paramiko
```

## 4. Write `connect_vm.py`

```python
import os
from dotenv import load_dotenv
from azure.identity import ClientSecretCredential
from azure.keyvault.secrets import SecretClient
import paramiko

load_dotenv()

credential = ClientSecretCredential(
    tenant_id=os.environ["AZURE_TENANT_ID"],
    client_id=os.environ["AZURE_CLIENT_ID"],
    client_secret=os.environ["AZURE_CLIENT_SECRET"],
)

vault_url = f"https://{os.environ['AZURE_VAULT_NAME']}.vault.azure.net"
kv_client = SecretClient(vault_url=vault_url, credential=credential)

username = kv_client.get_secret("vm-admin-username").value
password = kv_client.get_secret("vm-admin-password").value

vm_ip = os.environ["VM_PUBLIC_IP"]

ssh = paramiko.SSHClient()
ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
ssh.connect(vm_ip, username=username, password=password)

stdin, stdout, stderr = ssh.exec_command("systemctl status sshd")
print(stdout.read().decode())

ssh.close()
```

## 5. Add the VM's public IP to `.env`

```bash
az vm show -d --resource-group rg-ai-agent-lab --name WEB01 --query publicIps -o tsv
```

```bash
echo "VM_PUBLIC_IP=<ip-from-above>" >> .env
```

## 6. Run it

```bash
python connect_vm.py
```

Expected: output from the VM showing `sshd` is active and running, ending with a log line like `Accepted password for azureuser from <ip> ssh2` — confirmation that the credential retrieved from Key Vault was used to open a real SSH session.

> Worth noting: the VM's SSH log will likely also show entries like `Invalid user gpadmin from <ip>` — these are automated bots scanning the public internet for weak logins, unrelated to this script. It's a good real-world reminder of exactly why the credential lives in a vault instead of a config file: the VM is being probed constantly the moment it's reachable.

## 7. Wrapping Up

The credentials sitting in Key Vault got put to actual use.

Completed:

- Confirmed SSH was reachable on `WEB01`.
- Wrote a script that authenticates as `ai-infra-agent`, retrieves the VM's username and password from Key Vault, and opens a real SSH session — no credentials hardcoded anywhere.
- Verified success directly from the VM's own SSH log: `Accepted password for azureuser`, confirming the vault-retrieved credential actually worked.

The identity, the vault, and the VM are now fully connected — proven with a live session, not just a token or a role assignment.

**Next up — Part 4: giving the AI agent a set of approved commands to run once it's connected.**
