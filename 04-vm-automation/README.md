# Article 4: VM Automation Layer — From One Command to a Real Task Library

## Goal

Turn the single hardcoded `systemctl status sshd` call from Part 3 into a small, reusable library of approved administrative tasks — check disk, check CPU, list processes, list running services, restart a service — that the AI agent can call by name instead of by raw shell command. This becomes the layer the natural-language agent (Part 7) sits on top of.

## Step 1 — Design the task interface

Before writing code, decide the shape of a "task." Keep it simple and structured, since this becomes the contract the AI agent uses later:

```python
TASKS = {
    "check_disk": "df -h",
    "check_cpu": "top -bn1 | head -5",
    "get_processes": "ps aux --sort=-%cpu | head -10",
    "get_services": "systemctl list-units --type=service --state=running",
}
```

`restart_service` is handled separately in Step 4, since it's the one task that takes a parameter — the first place where user input becomes part of a command, and the seed of why guardrails (Part 5) matter.

## Step 2 — Refactor the SSH connection into a reusable module

Rather than one-off scripts, wrap the vault-fetch + SSH-connect logic from Part 3 into a function you can call repeatedly. This goes in a new file, `vm_tasks.py`:

```python
import os
from dotenv import load_dotenv
from azure.identity import ClientSecretCredential
from azure.keyvault.secrets import SecretClient
import paramiko

load_dotenv()

def get_ssh_client():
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
    return ssh
```

## Step 3 — Add the task runner

Still in `vm_tasks.py`:

```python
TASKS = {
    "check_disk": "df -h",
    "check_cpu": "top -bn1 | head -5",
    "get_processes": "ps aux --sort=-%cpu | head -10",
    "get_services": "systemctl list-units --type=service --state=running",
}

def run_task(task_name, ssh):
    if task_name not in TASKS:
        raise ValueError(f"Unknown task: {task_name}")

    command = TASKS[task_name]
    stdin, stdout, stderr = ssh.exec_command(command)
    output = stdout.read().decode()
    error = stderr.read().decode()

    return {
        "task": task_name,
        "command": command,
        "output": output,
        "error": error,
    }
```

## Step 4 — Add the parameterized task with an explicit allowlist

Also in `vm_tasks.py`. This is the one task that accepts a parameter, and the allowlist here is the project's first real guardrail — ahead of the dedicated guardrails article:

```python
APPROVED_SERVICES = ["ssh", "cron", "nginx"]  # explicit allowlist, not free text

def restart_service(service_name, ssh):
    if service_name not in APPROVED_SERVICES:
        raise PermissionError(f"'{service_name}' is not an approved service to restart.")

    command = f"sudo systemctl restart {service_name}"
    stdin, stdout, stderr = ssh.exec_command(command)
    return {
        "task": "restart_service",
        "command": command,
        "output": stdout.read().decode(),
        "error": stderr.read().decode(),
    }
```

## Step 5 — Run all tasks end to end

Create `run_all_tasks.py`:

```python
from vm_tasks import get_ssh_client, run_task, TASKS

ssh = get_ssh_client()

for task_name in TASKS:
    result = run_task(task_name, ssh)
    print(f"\n=== {result['task']} ===")
    print(result['output'])

ssh.close()
```

Run it:

```bash
python run_all_tasks.py
```

Expected: four labeled sections in the output — disk usage, CPU snapshot, running processes, active services — each pulled live from `WEB01` over the same vault-authenticated SSH session built in Part 3.

## Step 6 — Verify the guardrail actually blocks unapproved input

Create `test_guardrail.py`:

```python
from vm_tasks import get_ssh_client, restart_service

ssh = get_ssh_client()

# should succeed — "ssh" is in APPROVED_SERVICES
print(restart_service("ssh", ssh))

# should raise PermissionError — not in the allowlist
print(restart_service("rm -rf /", ssh))

ssh.close()
```

Run it:

```bash
python test_guardrail.py
```

Expected: the first call succeeds and restarts the SSH service; the second raises `PermissionError` before anything reaches the VM — the arbitrary string never gets passed to the shell.

## Wrapping Up

The AI agent now has a real set of tasks to work with, instead of one hardcoded command.

**Completed:**

- Refactored the vault-to-VM connection from Part 3 into a reusable `get_ssh_client()` function.
- Built a task library covering disk, CPU, process, and service checks — callable by name, not by raw shell string.
- Added the one parameterized task (`restart_service`) behind an explicit allowlist, blocking anything outside `APPROVED_SERVICES`.
- Verified the guardrail live: an approved service restarts successfully, an unapproved input is rejected before it ever reaches the VM.

This task library is what the natural-language layer in Part 7 will eventually call — turning "restart SSH" into `restart_service("ssh")` instead of freeform shell execution.

**Next up — Part 5: Guardrails & Approval Gates, adding human-in-the-loop confirmation before any destructive action runs.**
