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
* Access: SSH (PowerShell on Windows)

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

> Run **from local PowerShell**, not inside SSH.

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

* File downloaded to:

  ```
  C:\Users\<USERNAME>\workflows.json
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
| `PS C:\Users\...>` | Local machine        |

### Rule

> `scp` **must always be executed from the local machine**, never from inside the VPS.

---

## Known Issues & Resolutions

### `Connection timed out` during `scp`

**Cause**

* SSH client in a bad state
* Cached or stuck session

**Resolution**

* Close PowerShell completely
* Open a new PowerShell window
* Re-run the same `scp` command

No command changes required.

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
n8n export:workflow --all --output=/home/node/workflows_YYYY-MM-DD.json
```

---

## Final Status
