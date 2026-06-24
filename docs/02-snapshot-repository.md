# 02 — Snapshot Repository

Before taking a pre-upgrade snapshot, confirm the snapshot repository is registered correctly
and accessible from all nodes.
All commands rely on the session variables defined in the [README](../README.md#session-variables).

---

## Table of Contents

- [List Existing Repositories](#list-existing-repositories)
- [Inspect Repository Settings](#inspect-repository-settings)
- [Re-register the Repository](#re-register-the-repository)
- [Verify All Nodes Can Access the Repository](#verify-all-nodes-can-access-the-repository)

---

## List Existing Repositories

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_snapshot/_all?pretty" -Credential $Cred
```

> If a repository already exists and its settings look correct, skip to
> [Verify All Nodes Can Access the Repository](#verify-all-nodes-can-access-the-repository).

---

## Inspect Repository Settings

```powershell
(Invoke-RestMethod -Uri "$BaseUrl/_snapshot/<repo-name>?pretty" -Credential $Cred) | ConvertTo-Json -Depth 6
```

> Confirm that the `location` value **exactly matches** the `path.repo` value set in
> `elasticsearch.yml` on all nodes. A mismatch will cause snapshot operations to fail.

---

## Re-register the Repository

If the repository is missing, or its `location` does not match `path.repo`, delete it and recreate it.

**Delete the existing repository:**

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_snapshot/<repo-name>" -Method DELETE -Credential $Cred
```

**Register with the correct location:**

```powershell
$RepoBody = @{ type = "fs"; settings = @{ location = "<path.repo-value>"; compress = $true } } | ConvertTo-Json
Invoke-RestMethod -Uri "$BaseUrl/_snapshot/<repo-name>" -Method PUT -Body $RepoBody -ContentType "application/json" -Credential $Cred
```

> Replace `<path.repo-value>` with the exact value configured in `elasticsearch.yml`.
>
> **UNC paths:** Use double-backslash escaping inside the JSON string, for example:
> `"\\\\SERVER\\ShareName\\elasticsearch-backup"` — or use forward slashes:
> `"//SERVER/ShareName/elasticsearch-backup"`.
>
> The `path.repo` setting in `elasticsearch.yml` must be configured on **all nodes**
> and must match the location registered here before the repository can be used.

**Confirm the settings were saved correctly:**

```powershell
(Invoke-RestMethod -Uri "$BaseUrl/_snapshot/<repo-name>?pretty" -Credential $Cred) | ConvertTo-Json -Depth 6
```

---

## Verify All Nodes Can Access the Repository

```powershell
Invoke-RestMethod -Uri "$BaseUrl/_snapshot/<repo-name>/_verify" -Method POST -Credential $Cred
```

> The response lists every node that successfully accessed the repository.
> All nodes in the cluster must appear in the result before proceeding.
> If any node is missing, check that `path.repo` is set correctly on that node
> and that the network share is reachable from it.
