# 03 — Pre-Upgrade Snapshot

Take a full cluster snapshot **before starting any upgrade activity**.
This is your rollback point if anything goes wrong during the upgrade.
All commands rely on the session variables defined in the [README](../README.md#session-variables).

---

## Table of Contents

- [Take a Full Snapshot](#take-a-full-snapshot)
- [Monitor Snapshot Progress](#monitor-snapshot-progress)
- [Confirm Snapshot Succeeded](#confirm-snapshot-succeeded)

---

## Take a Full Snapshot

The snapshot name includes a timestamp to make it easy to identify later:

```powershell
$SnapshotName = "pre-upgrade-" + (Get-Date -Format "yyyyMMdd-HHmmss")
$SnapshotBody = @{ indices = "*"; include_global_state = $true } | ConvertTo-Json
Invoke-RestMethod -Uri "$BaseUrl/_snapshot/<repo-name>/$SnapshotName" -Method PUT -Body $SnapshotBody -ContentType "application/json" -Credential $Cred
```

> - `indices = "*"` captures all indices including system indices.
> - `include_global_state = $true` captures cluster settings, index templates, and ILM policies.
> - Note down the value of `$SnapshotName` — you will need it in the next steps.

---

## Monitor Snapshot Progress

The snapshot runs asynchronously. Poll its status until `state` shows `SUCCESS`:

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_snapshot/<repo-name>/$SnapshotName/_status" -Credential $Cred
```

> Run this command repeatedly until the snapshot completes.
> For large clusters this may take several minutes.
> A `state` of `IN_PROGRESS` is normal while it is running.

---

## Confirm Snapshot Succeeded

```powershell
(Invoke-RestMethod -Uri "$BaseUrl/_snapshot/<repo-name>/$SnapshotName?pretty" -Credential $Cred) | ConvertTo-Json -Depth 6
```

> Before proceeding to the upgrade, confirm:
> - `state` is `SUCCESS`
> - `failures` array is empty
> - `shards.failed` is `0`
>
> Do not proceed with the upgrade until the snapshot is confirmed successful.
