# 04 — Rolling Node Upgrade

This document covers the per-node upgrade steps for a rolling Elasticsearch upgrade with zero downtime.
All commands rely on the session variables defined in the [README](../README.md#session-variables).

---

## Table of Contents

- [Upgrade Order](#upgrade-order)
- [Per-Node Pattern Overview](#per-node-pattern-overview)
- [Step 1 — Disable Shard Allocation](#step-1--disable-shard-allocation)
- [Step 2 — Flush Indices](#step-2--flush-indices)
- [Step 3 — Install Plugins on the New Version](#step-3--install-plugins-on-the-new-version)
- [Step 4 — Stop and Remove the Old Service](#step-4--stop-and-remove-the-old-service)
- [Step 5 — Backup Current Config](#step-5--backup-current-config)
- [Step 6 — Carry Config to the New Install](#step-6--carry-config-to-the-new-install)
- [Step 7 — Register and Start the New Service](#step-7--register-and-start-the-new-service)
- [Step 8 — Verify the Node Rejoined](#step-8--verify-the-node-rejoined)
- [Step 9 — Re-enable Shard Allocation](#step-9--re-enable-shard-allocation)
- [Master Node — Additional Notes](#master-node--additional-notes)
- [Expected Cluster State Between Node Upgrades](#expected-cluster-state-between-node-upgrades)

---

## Upgrade Order

```
Non-master node 1  →  Non-master node 2  →  Master node
```

RDP into each node and run the steps below. Complete all steps on one node —
including confirming cluster health — before moving to the next.

---

## Per-Node Pattern Overview

| Step | Action                                               |
|------|------------------------------------------------------|
| 1    | Disable shard allocation                             |
| 2    | Flush indices                                        |
| 3    | Install plugins on the new install directory         |
| 4    | Stop old service and remove its registration         |
| 5    | Backup current config                                |
| 6    | Carry config files to the new install                |
| 7    | Register and start the new service                   |
| 8    | Verify the node rejoined the cluster                 |
| 9    | Re-enable shard allocation and confirm health        |

---

## Step 1 — Disable Shard Allocation

Prevents Elasticsearch from attempting to rebalance shards while the node is down:

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_cluster/settings" -Method PUT -Body '{"persistent":{"cluster.routing.allocation.enable":"primaries"}}' -ContentType "application/json" -Credential $Cred
```

---

## Step 2 — Flush Indices

Ensures all in-memory operations are written to disk before the node stops:

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_flush" -Method POST -Credential $Cred
```

---

## Step 3 — Install Plugins on the New Version

First, check what is already installed on the new version's directory:

```powershell
cd <new-install-path>\bin
.\elasticsearch-plugin.bat list
```

Install any plugins that are missing. The following were required in this environment —
adjust to match what your cluster uses:

```powershell
cd <new-install-path>\bin
.\elasticsearch-plugin.bat install "file:///<path-to-plugin-zips>/analysis-icu-<version>.zip"
```

```powershell
.\elasticsearch-plugin.bat install "file:///<path-to-plugin-zips>/analysis-kuromoji-<version>.zip"
```

```powershell
.\elasticsearch-plugin.bat install "file:///<path-to-plugin-zips>/analysis-smartcn-<version>.zip"
```

```powershell
.\elasticsearch-plugin.bat install "file:///<path-to-plugin-zips>/analysis-stempel-<version>.zip"
```

Confirm all expected plugins are now present:

```powershell
.\elasticsearch-plugin.bat list
```

> - Use `file:///` (three forward slashes) for local file paths.
> - The plugin ZIP file name must exactly match the target Elasticsearch version.
> - Plugin ZIP files must be located on the local node — not a network share — for the install to succeed.

---

## Step 4 — Stop and Remove the Old Service

Stop the running service:

```powershell
Stop-Service elasticsearch-service-x64
```

Remove the old service registration (it points at the old install path):

```powershell
cd <old-install-path>\bin
.\elasticsearch-service.bat remove elasticsearch-service-x64
```

> Removing the old registration is required before registering the new one at a different path.
> Skipping this step will cause a service registration conflict.

---

## Step 5 — Backup Current Config

Create a backup of the current config before overwriting anything:

```powershell
New-Item -ItemType Directory -Path "<backup-path>\<node-name>-config-backup" -Force
Copy-Item "<old-install-path>\config\*" "<backup-path>\<node-name>-config-backup\" -Recurse -Force
```

> This backup is a safety net. Keep it until the cluster has been stable for a reasonable period.
> You can do this manually through Windows GUI.

---

## Step 6 — Carry Config to the New Install

Copy the key config files from the old install to the new one:

> Prefer not to copy the whole file, just copy the essential configs to the new elasticsearch.yml.

```powershell
Copy-Item "<old-install-path>\config\elasticsearch.yml" "<new-install-path>\config\elasticsearch.yml" -Force
```

```powershell
Copy-Item "<old-install-path>\config\log4j2.properties" "<new-install-path>\config\log4j2.properties" -Force
```

```powershell
Copy-Item "<old-install-path>\data\" "<new-install-path>\data\" -Force
```
> You can do these manually through Windows GUI.

> **Important — check these before starting the new service:**
>
> 1. **`cluster.initial_master_nodes`** — Remove this setting from `elasticsearch.yml` if it is present.
>    It is only valid for brand-new cluster bootstrapping and will cause master-not-discovered errors
>    on an existing cluster.
>
> 2. **`path.data`** — Confirm this is explicitly set to the existing data directory.
>    The new install does not inherit it from the old one and defaults to its own install path,
>    which would cause the node to start with no data.
>
> 3. **Heap settings** — Confirm `-Xms` and `-Xmx` are consistent between old and new `jvm.options`:

```powershell
Select-String -Path "<new-install-path>\config\jvm.options" -Pattern "^-Xm[sx]"
Select-String -Path "<old-install-path>\config\jvm.options" -Pattern "^-Xm[sx]"
```

> `-Xms` must not be greater than `-Xmx`. A mismatch will prevent the service from starting.
> Prefer to adjust their values to be half of your VMs Memory.


---

## Step 7 — Register and Start the New Service

```powershell
cd <new-install-path>\bin
.\elasticsearch-service.bat install elasticsearch-service-x64
```

```powershell
Set-Service elasticsearch-service-x64 -StartupType Automatic
```

```powershell
Start-Service elasticsearch-service-x64
```

If the service fails to start, check the logs before retrying:

```powershell
Get-Content "<new-install-path>\logs\elasticsearch-service-x64-stderr-<date>.log" -Tail 30
```

Or you can test the service first to see the logs directly without installing using:

```powershell
cd <new-install-path>\bin
.\elasticsearch-service.bat
```

---

## Step 8 — Verify the Node Rejoined

Wait a moment for the node to fully start, then confirm it appears in the cluster on the new version:

```powershell
Start-Sleep -Seconds 25
Invoke-RestMethod -Uri "$BaseUrl/_cat/nodes?v&h=name,ip,version,master,node.role" -Credential $Cred
```

> The upgraded node should appear with the new version number.
> Do not proceed to the next node until this is confirmed.

---

## Step 9 — Re-enable Shard Allocation

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_cluster/settings" -Method PUT -Body '{"persistent":{"cluster.routing.allocation.enable":null}}' -ContentType "application/json" -Credential $Cred
```

Confirm cluster health recovers before moving to the next node:

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_cluster/health?pretty" -Credential $Cred
```

> Wait for `status` to return to `green` before starting the next node's upgrade.
> You can check the cluster health from the browser through: http://NODE_IP/_cluster/health?pretty

---

## Master Node — Additional Notes

The master node follows the same steps above with one important difference:

**Update `$BaseUrl` to point at a different live node** before running any commands,
since the master will be restarting:

```powershell
$BaseUrl = "http://<other-node-ip>:9200"
```

> When the master node stops, Elasticsearch will automatically elect a new master
> from the remaining nodes. This is expected and requires no manual action.
> The cluster may be briefly unavailable for write operations during the election —
> this typically completes within seconds.

---

## Expected Cluster State Between Node Upgrades

| Situation                                      | Expected State | Action Required |
|------------------------------------------------|----------------|-----------------|
| Node is stopped, allocation disabled           | `yellow`       | None — expected |
| Node rejoined, allocation re-enabled           | `yellow`       | Wait for rebalance |
| Rebalance complete                             | `green`        | Proceed to next node |
| `red` at any point                             | `red`          | Stop and investigate |

> The cluster will show `yellow` between node upgrades because Elasticsearch will not
> place a replica shard of an already-upgraded primary onto a node still running the
> older version. This resolves automatically once the next node is upgraded and rejoins.
