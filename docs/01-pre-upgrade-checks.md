# 01 — Pre-Upgrade Checks

Run these checks on the cluster **before touching anything**.
All commands rely on the session variables defined in the [README](../README.md#session-variables).

---

## Table of Contents

- [Session Variables](#session-variables)
- [Cluster Health](#cluster-health)
- [Node Versions and Roles](#node-versions-and-roles)
- [Snapshot Repository Path](#snapshot-repository-path)
- [Deprecation Check](#deprecation-check)
- [Disk Space](#disk-space)
- [Confirm Install Directories](#confirm-install-directories)
- [Confirm Windows Service Name](#confirm-windows-service-name)
- [Installed Plugins on the Old Version](#installed-plugins-on-the-old-version)

---
## Session Variables

Set these once per PowerShell window before running any commands in this guide:

```powershell
$BaseUrl = "http://NODE_IP:9200"
$Cred = New-Object System.Management.Automation.PSCredential("elastic", (ConvertTo-SecureString "<elastic-password>" -AsPlainText -Force))
```

> **Notes:**
> - `elastic` is the default built-in Elasticsearch superuser.
> - Replace `NODE_IP` with the IP address of any live node in the cluster.
> - During the **master node upgrade**, update `$BaseUrl` to point at a different live node,
>   since the master will be restarting.

---


## Cluster Health

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_cluster/health?pretty" -Credential $Cred
```

> **Expected:** `status: green`
>
> Do not proceed if the cluster is `yellow` or `red`. Investigate and resolve any issues first.

---

## Node Versions and Roles

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_cat/nodes?v&h=name,ip,version,master,node.role" -Credential $Cred
```

> Note which node shows `*` in the `master` column — **that node must be upgraded last**.

---

## Snapshot Repository Path

Confirm `path.repo` is configured consistently across all nodes:

```powershell
(Invoke-RestMethod -Uri "$BaseUrl/_nodes/settings?filter_path=nodes.*.name,nodes.*.settings.path.repo" -Credential $Cred) | ConvertTo-Json -Depth 6
```

> All nodes must return the **same** `path.repo` value.
> If any node is missing it, add it to `elasticsearch.yml` and restart that node before proceeding.

---

## Deprecation Check

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_migration/deprecations?pretty" -Credential $Cred
```

> Review any critical deprecations before upgrading. Warnings can usually be addressed
> post-upgrade, but critical items should be resolved first.

---

## Disk Space

Run on **each node** via RDP:

```powershell
Get-Volume | Select-Object DriveLetter, FileSystemLabel, SizeRemaining, Size
```

> Ensure the drive hosting the install directory has enough free space to hold
> the new install alongside the old one.

---

## Confirm Install Directories

Run on **each node** — verify both old and new install directories exist before starting:

```powershell
Test-Path "<old-install-path>"
Test-Path "<new-install-path>"
```

> Both should return `True`. If the new install directory is missing on any node,
> extract the ZIP before proceeding.

---

## Confirm Windows Service Name

```powershell
Get-Service *elastic* | Select-Object Name, DisplayName, Status
```

> Note the exact service name — it is used in all start/stop/remove commands throughout this guide.
> The typical default is `elasticsearch-service-x64`.
> On Windows search, you can open "Services" then serach about Elasticsearch service, then stop and 
> start the service manually.

---

## Installed Plugins on the Old Version

Run on **each node** via RDP:

```powershell
cd <old-install-path>\bin
.\elasticsearch-plugin.bat list
```

> Record the output for each node. Every plugin listed here must be installed on the
> new version **before** starting the upgraded service on that node.
> See [04-rolling-node-upgrade.md](04-rolling-node-upgrade.md) for plugin installation steps.
