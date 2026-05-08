# n8n Workflows Backup (Docker · Self-Hosted VPS)

## Scope

This document describes the **validated and reproducible process** used to export **all n8n workflows** from a **self-hosted n8n instance running in Docker on a VPS**, and download them to a local machine.

> This reference covers **workflows only** (no credentials, no executions).

---

## Environment

* OS: Ubuntu 22.04 LTS (VPS)
* Provider: Hostinger VPS
* n8n: Self-Hosted
* Runtime: Docker
* Access: SSH
* Local machine: macOS / Windows (PowerShell)

---

## Preconditions

* SSH access to the VPS as `root`
* Docker installed and running
* n8n running in a Docker container named `n8n`
* Port `22` open for SSH

---

## Step 1: SSH into the VPS

```bash
ssh root@<VPS_IP>
```

### Expected prompt

```bash
root@<server-name>:~#
```

---

## Step 2: Verify n8n is running in Docker

```bash
docker ps
```

### Expected result

* A running container named `n8n`
* Image similar to `n8nio/n8n:latest`

---

## Step 3: Enter the n8n container

> Note: `bash` is **not available** in the official n8n image.

```bash
docker exec -it n8n sh
```

### Expected prompt

```bash
~ $
```

---

## Step 4: Export all workflows

```bash
n8n export:workflow --all --output=/home/node/workflows.json
```

### Expected output

```text
Successfully exported <N> workflows.
```

### Result

* File created inside container:

  ```
  /home/node/workflows.json
  ```

---

## Step 5: Verify export file

```bash
ls -lh /home/node/workflows.json
```

### Expected

* File exists
* Non-zero size (e.g. ~1–2 MB)

---

## Step 6: Exit the container

```bash
exit
```

### Back to VPS prompt

```bash
root@<server-name>:~#
```

---

## Step 7: Copy file from container to VPS filesystem

```bash
docker cp n8n:/home/node/workflows.json /root/workflows.json
```

### Result

* File now exists on the VPS at:

  ```
  /root/workflows.json
  ```

---

## Step 8: Exit the VPS

```bash
exit
```

> This step is mandatory before using `scp`.

---

## Step 9: Download the backup to the local machine

> Run **from your local terminal**, not inside SSH.

### Option A — macOS (Terminal / iTerm2)

```bash
scp root@<VPS_IP>:/root/workflows.json ~/Backups/n8n/workflows_$(date +%Y-%m-%d).json
```

If the folder does not exist yet, create it once:

```bash
mkdir -p ~/Backups/n8n
```

### Option B — Windows (PowerShell)

```powershell
scp root@<VPS_IP>:/root/workflows.json .
```

### First-time connection

* Confirm host authenticity with `yes`
* Enter VPS root password

### Expected output

```text
workflows.json 100%
```

### Result

* macOS: `~/Backups/n8n/workflows_YYYY-MM-DD.json`
* Windows: `C:\Users\<USERNAME>\workflows.json`

---

## Step 10: Verify the file locally

### macOS

```bash
ls -lh ~/Backups/n8n/
```

To open the folder in Finder:

```bash
open ~/Backups/n8n/
```

### Windows

```powershell
ls workflows.json
```

---

## File Characteristics

* `workflows.json` is **minified (single-line JSON)**
* This is **expected behavior**
* File is ready for:

  * Import into any n8n instance
  * Backup storage
  * Git versioning

---

## What This Backup Contains

* ✅ All workflows
* ✅ Nodes and connections
* ✅ Workflow settings

## What This Backup Does NOT Contain

* ❌ Credentials
* ❌ Executions history
* ❌ User accounts

---

## Operational Notes

### Prompt identification

| Prompt             | Meaning              |
| ------------------ | -------------------- |
| `root@server:~#`   | Inside VPS           |
| `~ $`              | Inside n8n container |
| `user@Mac ~ %`     | Local macOS terminal |
| `PS C:\Users\...>` | Local Windows shell  |

### Rule

> `scp` **must always be executed from the local machine**, never from inside the VPS.

---

## Known Issues & Resolutions

### `Permission denied` when running `/root/workflows.json` directly

**Cause**

* The file was executed instead of copied.
* `.json` files are not executables.

**Resolution**

* Do not run the file path as a command.
* Use `scp` from the local machine to download it.

---

### `Connection timed out` during `scp`

**Cause**

* SSH client in a bad state
* Cached or stuck session

**Resolution**

* Close the terminal completely
* Open a new terminal window
* Re-run the same `scp` command

No command changes required.

---

### macOS: `Host key verification failed`

**Cause**

* The VPS was reinstalled or its SSH host key changed.

**Resolution**

```bash
ssh-keygen -R <VPS_IP>
```

Then re-run the `scp` command and accept the new fingerprint.

---

## ⚠️ Important Note: Re-running the Export Command

### Command:

```bash
n8n export:workflow --all --output=/home/node/workflows.json
```

### Behavior:

* This command **does NOT create multiple files**
* It always writes to the **same path**
* If the file already exists, it will be **overwritten**

### Result:

* Running the command multiple times produces:

  ```
  /home/node/workflows.json
  ```

  **(one file only — always the latest export)**

### To keep multiple backups:

Use a different filename per run:

```bash
n8n export:workflow --all --output=/home/node/workflows_$(date +%Y-%m-%d).json
```

---

## Optional: One-Liner Backup from macOS

Runs the export inside the container, copies it to the VPS, then downloads to the Mac — all in one command (run locally on the Mac):

```bash
ssh root@<VPS_IP> "docker exec n8n n8n export:workflow --all --output=/home/node/workflows.json && docker cp n8n:/home/node/workflows.json /root/workflows.json" \
&& mkdir -p ~/Backups/n8n \
&& scp root@<VPS_IP>:/root/workflows.json ~/Backups/n8n/workflows_$(date +%Y-%m-%d).json
```

> Replace `<VPS_IP>` with your actual VPS IP.

---

## Final Status
