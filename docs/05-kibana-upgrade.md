# 05 — Kibana Upgrade

Upgrade Kibana **only after** all Elasticsearch nodes in the same cluster are running
the new version. Kibana is managed as a Windows service via **NSSM**.

---

## Table of Contents

- [Step 1 — Extract the New Kibana ZIP](#step-1--extract-the-new-kibana-zip)
- [Step 2 — Backup Current Kibana Config](#step-2--backup-current-kibana-config)
- [Step 3 — Carry Config to the New Install](#step-3--carry-config-to-the-new-install)
- [Step 4 — Verify Config Was Carried Correctly](#step-4--verify-config-was-carried-correctly)
- [Step 5 — Stop the Current Kibana Service](#step-5--stop-the-current-kibana-service)
- [Step 6 — Point NSSM at the New Install](#step-6--point-nssm-at-the-new-install)
- [Step 7 — Start Kibana and Verify](#step-7--start-kibana-and-verify)

---

## Step 1 — Extract the New Kibana ZIP

Use PowerShell to extract the ZIP — manual GUI extraction may hang on large files:

```powershell
Expand-Archive -Path "<path-to-zip>\kibana-<version>-windows-x86_64.zip" -DestinationPath "<target-parent-path>" -Force
```

Confirm the extracted directory name and path before continuing:

```powershell
Test-Path "<new-kibana-install-path>\bin\kibana.bat"
```

> The extracted folder name may differ from the ZIP file name — for example,
> `kibana-<version>` without the `-windows-x86_64` suffix.
> Confirm the actual path before using it in subsequent steps.

---

## Step 2 — Backup Current Kibana Config

```powershell
New-Item -ItemType Directory -Path "<backup-path>\kibana-config-backup" -Force
Copy-Item "<old-kibana-install-path>\config\*" "<backup-path>\kibana-config-backup\" -Recurse -Force
```

> You can do this manually through Windows GUI.

---

## Step 3 — Carry Config to the New Install

Copy `kibana.yml` from the old install to the new one:

```powershell
Copy-Item "<old-kibana-install-path>\config\kibana.yml" "<new-kibana-install-path>\config\kibana.yml" -Force
```

> You can do this manually through Windows GUI.

Copy the keystore if one exists:

```powershell
Copy-Item "<old-kibana-install-path>\config\kibana.keystore" "<new-kibana-install-path>\config\kibana.keystore" -Force -ErrorAction SilentlyContinue
```

> `-ErrorAction SilentlyContinue` allows the command to proceed silently if no keystore exists.
> You can skip this if your kibana is not secured

---

## Step 4 — Verify Config Was Carried Correctly

Confirm the key connection settings are present in the new config:

```powershell
Get-Content "<new-kibana-install-path>\config\kibana.yml" | Select-String "elasticsearch.hosts|elasticsearch.username|server.port"
```

> Prefer not to copy the whole file, just copy the essential configs to the new kibana.yml.

Also review the node options file (optional):

```powershell
Get-Content "<new-kibana-install-path>\config\node.options"
```

---

## Step 5 — Stop the Current Kibana Service

```powershell
Stop-Service kibana
```

---

## Step 6 — Point NSSM at the New Install

Update the NSSM service registration to point at the new Kibana install:

```powershell
cd <nssm-path>\win64
.\nssm.exe set kibana Application "<new-kibana-install-path>\bin\kibana.bat"
```

```powershell
.\nssm.exe set kibana AppDirectory "<new-kibana-install-path>\bin"
```

Confirm the new paths were saved:

```powershell
.\nssm.exe get kibana Application
.\nssm.exe get kibana AppDirectory
```

Confirm or set the dependency on the Elasticsearch service:

```powershell
.\nssm.exe set kibana DependOnService elasticsearch-service-x64
.\nssm.exe get kibana DependOnService
```

> Setting `DependOnService` ensures Kibana only starts after Elasticsearch is running.

---

## Step 7 — Start Kibana and Verify

```powershell
Start-Service kibana
```

Wait a moment, then confirm the service is running:

```powershell
Start-Sleep -Seconds 20
Get-Service kibana
```

Check the logs directory for any errors:

```powershell
Get-ChildItem "<new-kibana-install-path>\logs" -ErrorAction SilentlyContinue
```

> Kibana takes a minute or two to fully initialize after the service starts.
> Check the log files in the logs directory if the UI is not accessible shortly after startup.
