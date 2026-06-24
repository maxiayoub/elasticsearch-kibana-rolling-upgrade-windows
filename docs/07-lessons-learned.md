# 07 — Lessons Learned

Hard-won lessons from executing this upgrade. Each item here caused a real failure
or near-miss during the process — read through before starting.

---

## Table of Contents

- [1. Remove cluster.initial_master_nodes from elasticsearch.yml](#1-remove-clusterinitialmasternodes-from-elasticsearchyml)
- [2. Explicitly Set path.data in elasticsearch.yml](#2-explicitly-set-pathdata-in-elasticsearchyml)
- [3. Fix gc.log Path in jvm.options on Windows](#3-fix-gclog-path-in-jvmoptions-on-windows)
- [4. Heap Settings Must Be Consistent](#4-heap-settings-must-be-consistent)
- [5. UNC Paths in Snapshot Repository Require Careful Escaping](#5-unc-paths-in-snapshot-repository-require-careful-escaping)
- [6. Plugin ZIPs Must Match the Exact Target Version](#6-plugin-zips-must-match-the-exact-target-version)
- [7. Plugin ZIP Files Must Be Local to the Node](#7-plugin-zip-files-must-be-local-to-the-node)
- [8. Use PowerShell to Extract Large ZIP Files](#8-use-powershell-to-extract-large-zip-files)
- [9. Switch $BaseUrl Before Upgrading the Master Node](#9-switch-baseurl-before-upgrading-the-master-node)
- [10. Single-Line PowerShell Commands Only](#10-single-line-powershell-commands-only)
- [11. CCR Follower Index Recovery](#11-ccr-follower-index-recovery)

---

## 1. Remove `cluster.initial_master_nodes` from `elasticsearch.yml`

**What happened:** Leaving `cluster.initial_master_nodes` in the carried-forward config caused
the node to fail with a master-not-discovered error on startup.

**Why:** This setting is only valid during the very first bootstrap of a brand-new cluster.
On an existing cluster it conflicts with the cluster's stored state and prevents the node
from joining.

**Fix:** Remove `cluster.initial_master_nodes` from `elasticsearch.yml` before starting
the new service. It should not be present on any node in an already-running cluster.

---

## 2. Explicitly Set `path.data` in `elasticsearch.yml`

**What happened:** After carrying config forward, the new node started cleanly but with
no data — it had defaulted to a data directory inside the new install path.

**Why:** The new install does not inherit `path.data` from the old install. If `path.data`
is not explicitly set in `elasticsearch.yml`, Elasticsearch defaults to a `data` folder
inside its own install directory — which is empty.

**Fix:** Confirm `path.data` is explicitly set to the existing data directory in the
carried-forward `elasticsearch.yml` before starting the new service. Or copy the data folder to the new version directory.

---

## 3. Fix `gc.log` Path in `jvm.options` on Windows

**What happened:** The service failed to start due to an invalid GC log path.

**Why:** The default `jvm.options` may contain a relative path for the GC log file.
On Windows, relative paths are resolved against the working directory at runtime,
which may not be what is expected — especially when running as a service.

**Fix:** Replace any relative `gc.log` path in `jvm.options` with an absolute path, for example:

```
-Xlog:gc*,gc+age=trace,safepoint:file=<absolute-log-path>\gc.log:utctime,pid,tags:filecount=32,filesize=64m
```
Or, prefer not to copy the `jvm.options`. Use the default new one.

---

## 4. Heap Settings Must Be Consistent

**What happened:** The carried-forward `jvm.options` on one node had `-Xms` set greater
than `-Xmx`, which prevented the service from starting.

**Why:** When carrying JVM options forward, it is easy to end up with mismatched values
if the files were ever edited manually.

**Fix:** Always compare heap settings between old and new installs before starting the service:

```powershell
Select-String -Path "<new-install-path>\config\jvm.options" -Pattern "^-Xm[sx]"
Select-String -Path "<old-install-path>\config\jvm.options" -Pattern "^-Xm[sx]"
```

`-Xms` (initial heap) must be less than or equal to `-Xmx` (maximum heap).

> Prefer to adjust their values to be half of your VMs Memory.
---

## 5. UNC Paths in Snapshot Repository Require Careful Escaping

**What happened:** Snapshot repository registration failed with a path parse error when
using a UNC path.

**Why:** Backslashes in UNC paths must be double-escaped inside a JSON string.
A single backslash `\` in JSON is an escape character, so `\\server\share` must be
written as `\\\\server\\share`.

**Fix:** Use one of the following formats when registering the repository:

Double-escaped backslashes:
```
"\\\\SERVER\\ShareName\\elasticsearch-backup"
```

Or forward slashes, which are also valid on Windows:
```
"//SERVER/ShareName/elasticsearch-backup"
```

Also ensure the `path.repo` setting in `elasticsearch.yml` on every node uses
the same format and the same path.

---

## 6. Plugin ZIPs Must Match the Exact Target Version

**What happened:** Plugin installation failed because the ZIP file version did not match
the Elasticsearch version being installed.

**Why:** Elasticsearch enforces a strict version match between the plugin and the node.
A plugin built for `8.19.11` will not install on `8.19.12`.

**Fix:** Download plugin ZIPs that exactly match your target Elasticsearch version.
Double-check the version number in the ZIP filename before running the install command.

---

## 7. Plugin ZIP Files Must Be Local to the Node

**What happened:** Plugin installation from a network path failed intermittently.

**Why:** The `file:///` protocol used by `elasticsearch-plugin.bat install` resolves
paths locally on the node. Network shares may not resolve reliably depending on
service account permissions.

**Fix:** Copy all plugin ZIPs to a local directory on the node before installing:

```powershell
cd <new-install-path>\bin
.\elasticsearch-plugin.bat install "file:///<local-path-to-plugin-zips>/analysis-icu-<version>.zip"
```

---

## 8. Use PowerShell to Extract Large ZIP Files

**What happened:** Extracting the Kibana ZIP using Windows Explorer (GUI) hung
indefinitely and had to be cancelled.

**Why:** The Windows GUI extractor is unreliable with large ZIP files.

**Fix:** Always use `Expand-Archive` in PowerShell:

```powershell
Expand-Archive -Path "<path-to-zip>\kibana-<version>-windows-x86_64.zip" -DestinationPath "<target-parent-path>" -Force
```

---

## 9. Switch `$BaseUrl` Before Upgrading the Master Node

**What happened:** All API calls failed mid-upgrade because `$BaseUrl` was still pointing
at the master node while it was being stopped.

**Why:** Once the master node's service is stopped, its REST API becomes unavailable.
Any command targeting that IP will fail until the node restarts.

**Fix:** Before stopping the master node, update `$BaseUrl` to point at another live node:

```powershell
$BaseUrl = "http://<other-node-ip>:9200"
```

Use this updated `$BaseUrl` for all remaining commands including re-enabling
shard allocation and confirming the master rejoined.

---

## 10. Single-Line PowerShell Commands Only

**What happened:** Multi-line PowerShell commands with backtick (`` ` ``) line continuation
failed silently or produced unexpected results.

**Why:** Backtick line continuation in PowerShell is sensitive to trailing whitespace
and behaves inconsistently across different terminal environments and RDP sessions.

**Fix:** Write all commands as a single line. Every command in this guide follows this pattern.

---

## 11. CCR Follower Index Recovery

**What happened:** After the upgrade, one follower index entered a fatal retention lease error
and could not resume replication automatically.

**Why:** During the upgrade window, the leader cluster may advance its internal history
beyond the point the follower had retained, causing the lease to expire.

**Fix:** The recovery sequence for a broken follower index is:

**1. Pause the follower index:**
```powershell
Invoke-RestMethod -Uri "$BaseUrl/<index-name>/_ccr/pause_follow" -Method POST -Credential $Cred
```

**2. Close the index:**
```powershell
Invoke-RestMethod -Uri "$BaseUrl/<index-name>/_close" -Method POST -Credential $Cred
```

**3. Delete the index:**
```powershell
Invoke-RestMethod -Uri "$BaseUrl/<index-name>" -Method DELETE -Credential $Cred
```

**4. Re-create it as a follower:**
```powershell
$FollowBody = @{ remote_cluster = "<remote-cluster-alias>"; leader_index = "<index-name>" } | ConvertTo-Json
Invoke-RestMethod -Uri "$BaseUrl/<index-name>/_ccr/follow" -Method PUT -Body $FollowBody -ContentType "application/json" -Credential $Cred
```

> This sequence performs a full re-sync from the leader. For large indices this may take time.
> Confirm the follower index returns to `green` and CCR stats show active replication before closing.


Finally, you have to be aware of elasticsearch essentials, and don't run any command before you know what this command does. You can use a trusted AI Agent for help and guidiance.

Best of Luck :)