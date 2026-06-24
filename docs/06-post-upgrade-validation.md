# 06 — Post-Upgrade Validation

Run these checks after all nodes and Kibana have been upgraded in an environment.
All commands rely on the session variables defined in the [README](../README.md#session-variables).

---

## Table of Contents

- [Node Versions](#node-versions)
- [Cluster Health](#cluster-health)
- [Shard Allocation](#shard-allocation)
- [Snapshot Repository](#snapshot-repository)
- [Kibana](#kibana)
- [CCR Status (DR Environment Only)](#ccr-status-dr-environment-only)

---

## Node Versions

Confirm all nodes are running the new version:

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_cat/nodes?v&h=name,ip,version,master,node.role" -Credential $Cred
```

> All nodes must show the same target version number before the upgrade is considered complete.

---

## Cluster Health

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_cluster/health?pretty" -Credential $Cred
```

> Expected: `status: green`, `unassigned_shards: 0`, `initializing_shards: 0`.
> You can check the cluster health from the browser through: http://NODE_IP/_cluster/health?pretty

---

## Shard Allocation

Confirm shard allocation is fully re-enabled and no setting is lingering from the upgrade:

```powershell
(Invoke-RestMethod -Uri "$BaseUrl/_cluster/settings?pretty" -Credential $Cred) | ConvertTo-Json -Depth 6
```

> `cluster.routing.allocation.enable` should be `null` or absent.
> If it still shows `primaries`, re-enable it:

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_cluster/settings" -Method PUT -Body '{"persistent":{"cluster.routing.allocation.enable":null}}' -ContentType "application/json" -Credential $Cred
```

---

## Snapshot Repository

Verify the repository is still accessible from all nodes after the upgrade:

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_snapshot/<repo-name>/_verify" -Method POST -Credential $Cred
```

Take a post-upgrade snapshot to capture the clean upgraded state:

```powershell
$SnapshotName = "post-upgrade-" + (Get-Date -Format "yyyyMMdd-HHmmss")
$SnapshotBody = @{ indices = "*"; include_global_state = $true } | ConvertTo-Json
Invoke-RestMethod -Uri "$BaseUrl/_snapshot/<repo-name>/$SnapshotName" -Method PUT -Body $SnapshotBody -ContentType "application/json" -Credential $Cred
```

Monitor until complete:

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_snapshot/<repo-name>/$SnapshotName/_status" -Credential $Cred
```

---

## Kibana

- Open the Kibana UI in a browser and confirm it loads without errors.
- Navigate to **Stack Management → Stack Monitoring** to confirm all nodes are visible
  and reporting correctly.
- Check **Stack Management → Upgrade Assistant** to confirm no remaining critical issues.

---

## CCR Status (DR Environment Only)

If the environment uses Cross-Cluster Replication, confirm follower indices are still
actively replicating after the upgrade:

```powershell
(Invoke-RestMethod -Uri "$BaseUrl/_ccr/stats?pretty" -Credential $Cred) | ConvertTo-Json -Depth 6
```

Check the status of individual follower indices:

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_cat/indices?v&h=index,health,status,pri,rep" -Credential $Cred
```

> All follower indices should be `green` and `open`.
> If any index shows a CCR error, refer to the Elasticsearch CCR documentation
> for pause → resume or pause → close → delete → re-follow recovery procedures.
