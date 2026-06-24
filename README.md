# Elasticsearch & Kibana Rolling Upgrade on Windows Server

![Elasticsearch](https://img.shields.io/badge/Elasticsearch-8.19.12-005571?style=flat&logo=elasticsearch&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-8.19.14-E8478B?style=flat&logo=kibana&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20Server-0078D6?style=flat&logo=windows&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-PowerShell-2CA5E0?style=flat&logo=powershell&logoColor=white)
![Deployment](https://img.shields.io/badge/Deployment-Rolling%20Upgrade-brightgreen?style=flat)

A practical, step-by-step guide for performing a **rolling (zero-downtime) upgrade** of Elasticsearch
and Kibana on Windows Server using ZIP-based installations and PowerShell.

---

## Table of Contents

- [Environment Architecture](#environment-architecture)
- [Versions](#versions)
- [Downloads](#downloads)
- [Prerequisites](#prerequisites)
- [Session Variables](#session-variables)
- [Upgrade Order](#upgrade-order)
- [Repository Structure](#repository-structure)
- [Notes](#notes)

---

## Environment Architecture

| Environment    | Elasticsearch Nodes | Kibana        | Notes                      |
|----------------|---------------------|---------------|----------------------------|
| Staging        | 1 node              | None          | Single-node, no CCR        |
| Production     | 3 nodes             | 1 (on node 1) | CCR leader                 |
| DR             | 3 nodes             | 1 (on node 1) | CCR follower of Production |

- All Elasticsearch nodes run as **Windows services**.
- Kibana is managed via **NSSM** (Non-Sucking Service Manager).
- Plugins are installed **offline** from ZIP files — no internet access required on the servers.

---

## Versions

This guide was executed with the following versions:

| Component     | From   | To      |
|---------------|--------|---------|
| Elasticsearch | 8.16.1 | 8.19.12 |
| Kibana        | 8.16.1 | 8.19.14 |

> These are the versions this guide was tested with. Replace them with your own source and target
> versions as needed. The steps apply to any minor-version rolling upgrade within the **8.x** line.

---

## Downloads

### Elasticsearch & Kibana

Download past releases in ZIP format from the Elastic official archive:

> https://www.elastic.co/downloads/past-releases#elasticsearch

### Analysis Plugins

Replace `<version>` with your target Elasticsearch version number.

| Plugin             | Download URL                                                                                                          |
|--------------------|-----------------------------------------------------------------------------------------------------------------------|
| analysis-icu       | https://artifacts.elastic.co/downloads/elasticsearch-plugins/analysis-icu/analysis-icu-`<version>`.zip              |
| analysis-kuromoji  | https://artifacts.elastic.co/downloads/elasticsearch-plugins/analysis-kuromoji/analysis-kuromoji-`<version>`.zip    |
| analysis-smartcn   | https://artifacts.elastic.co/downloads/elasticsearch-plugins/analysis-smartcn/analysis-smartcn-`<version>`.zip      |
| analysis-stempel   | https://artifacts.elastic.co/downloads/elasticsearch-plugins/analysis-stempel/analysis-stempel-`<version>`.zip      |

> Only install the plugins your cluster actually uses. Check what is currently installed on the
> old version before upgrading — see [01-pre-upgrade-checks.md](docs/01-pre-upgrade-checks.md).

---

## Prerequisites

Ensure the following are in place **on each node** before starting:

- [ ] New Elasticsearch `.zip` extracted to a separate directory alongside the current install
- [ ] New Kibana `.zip` downloaded and ready to extract
- [ ] Offline analysis plugin ZIPs copied to each node
- [ ] Snapshot repository accessible and writable from all nodes
- [ ] RDP access to each node
- [ ] PowerShell available — all commands use `Invoke-RestMethod` with Basic Auth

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

## Upgrade Order

### Elasticsearch — Per Cluster

Always upgrade **non-master nodes first**, and the **master node last**:

```
Non-master node 1  →  Non-master node 2  →  Master node
```

Each node follows the same repeatable pattern:

| Step | Action                                                  |
|------|---------------------------------------------------------|
| 1    | Disable shard allocation                                |
| 2    | Flush indices                                           |
| 3    | Install required plugins on the new install directory   |
| 4    | Stop old service                                        |
| 5    | Remove old service registration                         |
| 6    | Register and start new service                          |
| 7    | Re-enable shard allocation                              |
| 8    | Confirm cluster health before moving to the next node   |

### Kibana — Per Cluster

Upgrade Kibana **only after** all Elasticsearch nodes in the same cluster are running the new version.

### Environment Order

Upgrade environments **independently**, in the following order:

```
Staging  →  DR  →  Production
```

- If the environment uses Cross-Cluster Replication, confirm follower indices are **Paused** before starting.
- You must disable the CCR (if configured) before touching anything on the DR and the Production.
- Open the Kibana UI in a browser: `http://NODE_IP:5601`
- Navigate to **Stack Management → Cross-Cluster Replication** to confirm all indices are Paused.
- Do the same to resume the follow of all indices (refer to the documentation).

> Refer to the Elasticsearch CCR documentation for pause → resume or
> pause → close → delete → re-follow recovery procedures.

---

## Repository Structure

```
elasticsearch-kibana-rolling-upgrade-windows/
│
├── README.md                           # This file
│
└── docs/
   ├── 01-pre-upgrade-checks.md        # Cluster health, node versions, disk space, deprecation check
   ├── 02-snapshot-repository.md       # Register and verify snapshot repository
   ├── 03-pre-upgrade-snapshot.md      # Full cluster snapshot before upgrade
   ├── 04-rolling-node-upgrade.md      # Per-node rolling upgrade steps
   ├── 05-kibana-upgrade.md            # Kibana service swap via NSSM
   ├── 06-post-upgrade-validation.md   # Final health and version verification
   └── 07-lessons-learned.md           # Common pitfalls and how to avoid them
```

---

## Notes

- **Keep old installs.** Old install directories and config backups should be retained after the
  upgrade as a safety net. Do not delete them until the cluster has been stable for a reasonable period.

- **CCR is safe during rolling upgrades.** Cross-Cluster Replication continues running as long as
  each node rejoins the cluster before shard allocation is re-enabled.

- **Single-line PowerShell only.** All commands in this guide are written as single-line PowerShell
  statements. Multi-line commands were found to be unreliable in the environments tested.
