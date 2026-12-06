
# Back Up and Restore BookStack

This guide shows administrators how to back up
a Docker-based BookStack deployment and restore
its data into a separate recovery instance.

The procedure uses an offline physical backup
of the application and database volumes.

> This procedure is intended for the local
> Docker deployment documented in this project.
> It requires temporary service downtime and
> is not a universal production backup solution.

## 1. Prerequisites

- A running BookStack deployment.
- Docker Desktop and Docker Compose.
- Windows PowerShell.
- Administrative access to the Docker environment.
- Administrative access to BookStack.
- Sufficient disk space for backups and recovery.
- Access to the original deployment configuration.

See [Deploy BookStack with Docker](../deployment/deploy-with-docker.md)
for deployment instructions.

### Tested Environment

| Component | Version |
| --- | --- |
| BookStack | v26.09.3 |
| MariaDB | 11.8.10 |
| Docker Engine | 28.4.0 |
| Docker Compose | v2.39.4-desktop.1 |
| Operating system | Windows 10 |
| Backup utility image | Alpine 3.22 |

## 2. Understand the Backup Scope

A recoverable BookStack deployment requires
both application files and database records.

| Component | Purpose |
| --- | --- |
| Application volume | Stores application configuration and persistent files. |
| Database volume | Stores MariaDB data and configuration. |
| compose.yaml | Defines the deployment services and configuration. |
| .env | Contains application and database credentials. |
| Image digests | Identify the deployed container images. |
| SHA-256 checksums | Support archive integrity verification. |

Preserve the original application encryption key.

Replacing APP_KEY during recovery can affect
encrypted authentication data and other
application security functions.

### Backup Method

This guide uses a cold backup:

1. Stop application and database services.
2. Archive both persistent volumes.
3. Preserve deployment configuration.
4. Validate the backup archives.
5. Restart the original services.

Stopping the services prevents application writes
and database transactions during volume copying.

Do not use this procedure to copy an actively
running MariaDB data directory.

## 3. Create the Backup

Open PowerShell and run the following commands.

### 3.1. Prepare the Backup Environment

```powershell
$ErrorActionPreference = "Stop"

function Run-Docker {
    & docker @args
    if ($LASTEXITCODE -ne 0) {
        throw "Docker command failed."
    }
}

$source = "$HOME\bookstack-local"
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"
$backup = "$HOME\bookstack-backups\$stamp"

Set-Location $source

New-Item -ItemType Directory `
    -Path $backup -Force | Out-Null

Run-Docker pull alpine:3.22
```

The backup directory is separate from the
public documentation repository.

### 3.2. Archive Persistent Data

```powershell
try {
    Run-Docker compose stop

    Copy-Item compose.yaml -Destination $backup
    Copy-Item .env -Destination $backup

    Run-Docker run --rm `
        --volumes-from bookstack:ro `
        --mount "type=bind,source=$backup,target=/backup" `
        alpine:3.22 tar -czf `
        /backup/bookstack-files.tar.gz -C /config .

    Run-Docker run --rm `
        --volumes-from bookstack-db:ro `
        --mount "type=bind,source=$backup,target=/backup" `
        alpine:3.22 tar -czf `
        /backup/mariadb-data.tar.gz -C /config .

    Run-Docker run --rm `
        --mount "type=bind,source=$backup,target=/backup,readonly" `
        alpine:3.22 sh -c 'tar -tzf /backup/bookstack-files.tar.gz >/dev/null && tar -tzf /backup/mariadb-data.tar.gz >/dev/null'

    Get-FileHash "$backup\*.tar.gz" -Algorithm SHA256 |
        Export-Csv "$backup\checksums.csv" -NoTypeInformation

    Write-Host "BACKUP COMPLETED" -ForegroundColor Green
}
finally {
    Run-Docker compose start
}

Get-ChildItem $backup -Force |
    Select-Object Name, Length

Write-Host "Backup directory: $backup"
```

The temporary Alpine containers mount the
existing data volumes in read-only mode.

The finally block attempts to restart the
original services even if a backup operation
fails.

Check the container status after backup:

```powershell
docker compose ps
```

## 4. Verify the Backup

The backup directory should contain:

    YYYYMMDD-HHMMSS/
    ├── .env
    ├── compose.yaml
    ├── bookstack-files.tar.gz
    ├── mariadb-data.tar.gz
    └── checksums.csv

### Recorded Backup Result

During testing, the following files were created:

| File | Size (bytes) |
| --- | ---: |
| .env | 158 |
| compose.yaml | 990 |
| bookstack-files.tar.gz | 183249 |
| mariadb-data.tar.gz | 2376401 |
| checksums.csv | 320 |

File sizes depend on the amount of stored data.

The existence of backup files does not, by
itself, establish that recovery is possible.

### Verify Archive Checksums

Run:

```powershell
Import-Csv "$backup\checksums.csv" |
    ForEach-Object {
        $file = Join-Path $backup (
            Split-Path $_.Path -Leaf
        )

        $actual = (
            Get-FileHash $file -Algorithm SHA256
        ).Hash

        if ($actual -ne $_.Hash) {
            throw "Checksum mismatch: $file"
        }

        Write-Host "Checksum PASS: $(Split-Path $file -Leaf)"
    }
```

If a checksum does not match, do not continue
with recovery until the discrepancy is resolved.

Checksums detect changes relative to the
recorded archive hashes. They do not provide
encryption or prove that a backup is complete.

### Verify Archive Readability

```powershell
Run-Docker run --rm `
    --mount "type=bind,source=$backup,target=/backup,readonly" `
    alpine:3.22 sh -c 'tar -tzf /backup/bookstack-files.tar.gz >/dev/null && tar -tzf /backup/mariadb-data.tar.gz >/dev/null'

Write-Host "ARCHIVE VALIDATION PASSED"
```

Successful archive validation is an initial
integrity check. A recovery test is still required.

## 5. Prepare an Isolated Recovery Instance

Do not restore the backup directly over the
original application and database volumes.

Create a separate Docker Compose project with
new containers and named volumes.

This example uses the same application URL as
the original deployment.

The original deployment must therefore be stopped
before the recovery instance starts.

### 5.1. Create the Recovery Directory

Run the following commands in the same PowerShell
session used to create the backup:

```powershell
$restoreProject = "bookstack-recovery-$stamp"
$restoreDir = "$HOME\$restoreProject"

New-Item -ItemType Directory `
    -Path $restoreDir | Out-Null

Copy-Item "$backup\.env" $restoreDir
```

If using a new PowerShell session, initialize
the source, backup, stamp, and Run-Docker
definitions before continuing.

Use a new recovery project name and empty
destination volumes for each recovery attempt.

### 5.2. Pin the Container Images

Use the image digests recorded during the
original deployment.

This reduces compatibility risks associated
with changes to the latest image tags.

```powershell
$config = Get-Content "$backup\compose.yaml" -Raw

$config = $config.Replace(
    "lscr.io/linuxserver/bookstack:latest",
    "lscr.io/linuxserver/bookstack@sha256:b78cfdc9035b4edc0195901fdf655591ddfce7245ebd5e282af5fdbef2fe1220"
)

$config = $config.Replace(
    "lscr.io/linuxserver/mariadb:latest",
    "lscr.io/linuxserver/mariadb@sha256:86d717f66b8319b6505aaf7864aac806959f2689a2aba70c85639a073eb6c5e7"
)
```

These digests identify the images used in
the recorded test.

For a different deployment, use the digests
corresponding to that deployment's backup.

Do not assume that physical database files
are compatible with arbitrary MariaDB versions.

### 5.3. Assign Unique Container Names

```powershell
$config = $config -replace `
    '(?m)^    container_name: bookstack\r?$', `
    "    container_name: ${restoreProject}-app"

$config = $config -replace `
    '(?m)^    container_name: bookstack-db\r?$', `
    "    container_name: ${restoreProject}-db"

$config | Set-Content `
    "$restoreDir\compose.yaml" -Encoding ASCII
```

These replacements assume the Compose file
from the deployment guide.

If the source configuration differs, review
the resulting service names, volume definitions,
image references, and port mappings before
proceeding.

Do not publish resolved Compose configuration
containing sensitive environment variables.

## 6. Restore Application and Database Volumes

Create the recovery containers without
starting their services:

```powershell
Set-Location $restoreDir

Run-Docker compose -p $restoreProject config --quiet
Run-Docker compose -p $restoreProject create
```

Restore the application files:

```powershell
Run-Docker run --rm `
    --volumes-from "${restoreProject}-app" `
    --mount "type=bind,source=$backup,target=/backup,readonly" `
    alpine:3.22 tar -xzf `
    /backup/bookstack-files.tar.gz -C /config
```

Restore the database files:

```powershell
Run-Docker run --rm `
    --volumes-from "${restoreProject}-db" `
    --mount "type=bind,source=$backup,target=/backup,readonly" `
    alpine:3.22 tar -xzf `
    /backup/mariadb-data.tar.gz -C /config
```

Restore the database volume before starting
the BookStack application.

The recovery containers use separate volumes
associated with the new Compose project.

The original deployment volumes remain unchanged.

## 7. Start the Recovery Instance

Both deployments use port 6875.

Stop the original services before starting
the recovery services:

```powershell
Set-Location $source
Run-Docker compose stop

try {
    Set-Location $restoreDir

    Run-Docker compose -p $restoreProject start
    Run-Docker compose -p $restoreProject ps

    Write-Host "RECOVERY INSTANCE STARTED"
}
catch {
    Set-Location $restoreDir
    docker compose -p $restoreProject stop

    Set-Location $source
    docker compose start
    throw
}
```

The successful start of containers does not
guarantee that the application is ready.

Inspect container logs if BookStack is unavailable.

## 8. Verify the Recovery

### 8.1. Confirm the Active Instance

Run:

```powershell
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

The recorded recovery test displayed:

| Container | Status | Ports |
| --- | --- | --- |
| bookstack-recovery-20261207-024245-app | Up | 127.0.0.1:6875->80/tcp |
| bookstack-recovery-20261207-024245-db | Up | 3306/tcp |

Confirm that the recovery containers, rather
than the original containers, serve the
application.

### 8.2. Verify Administrator Access

Open a private browser session and navigate to:

http://localhost:6875

Sign in using the administrator credentials
that were valid when the backup was created.

Confirm that the application loads successfully.

### 8.3. Verify Recovered Content

Open:

    Deployment Verification
    └── Persistence Test

Confirm that the page contains the original
content:

    This page verifies persistent storage in
    the BookStack Docker deployment.

Confirm that the subsequent update is also present:

    This content was updated by the
    Engineering Editor account.

During testing, the restored page displayed
Revision #2 and identified Engineering Editor
as the user who updated the content.

### 8.4. Verify Roles and Accounts

Navigate to Settings > Roles.

Check that custom roles and their assigned
permission counts match the source environment.

The recovery test displayed:

| Role | Assigned users | Permissions |
| --- | ---: | ---: |
| Engineering Editor | 1 | 5 |
| Tạo Engineering Viewer | 1 | 4 |

The Viewer role name reflects the actual
configuration captured during testing.

Navigate to Settings > Users to verify the
individual recovered accounts.

For stronger verification, authenticate
using each recovered test account and check
its permissions.

Individual recovered user authentication
was not tested in the recorded recovery exercise.

## 9. Return to the Original Deployment

After completing recovery verification, stop
the recovery services:

```powershell
Set-Location $restoreDir

Run-Docker compose -p $restoreProject stop
```

Restart the original deployment:

```powershell
Set-Location $source

Run-Docker compose start
Run-Docker compose ps
```

Confirm that the original application and
database containers are running.

Open BookStack and verify application access.

The recovery instance can remain stopped
for future inspection.

Do not remove the backup archives or recovery
volumes until the recovery results have been
reviewed.

## 10. Troubleshooting

### Backup Archive Cannot Be Read

- Confirm that the archive exists.
- Check its file size.
- Verify its SHA-256 checksum.
- Inspect the output of the tar command.

Do not extract a backup that fails integrity
validation.

### Recovery Container Cannot Start

Check the recovery container logs:

```powershell
docker compose -p $restoreProject logs --tail 80
```

Review:

- Container image compatibility.
- Recovered configuration.
- File ownership and permissions.
- Database initialization errors.

### Port 6875 Is Already in Use

Check running containers:

```powershell
docker ps
```

Confirm that the original BookStack
deployment is stopped before starting
the recovery instance.

### Administrator Authentication Fails

Verify that:

- The database archive was restored.
- The original APP_KEY was preserved.
- The restored database configuration is correct.
- The credentials match the backup state.

Do not automatically replace the application
key or delete database volumes.

### Recovery Instance Displays Missing Content

Confirm that the browser is connected
to the intended recovery instance.

Review the restored volumes and backup
creation time.

A backup cannot contain changes made after
that backup was created.

## 11. Backup Security and Maintenance

Backup archives may contain sensitive information.

Protect:

- Application encryption keys.
- Database credentials.
- User account records.
- Internal documentation.
- Uploaded files.

Do not commit backup archives or environment
files to public repositories.

For operational environments:

- Store protected backup copies on separate devices.
- Restrict access to backup locations.
- Define a backup frequency and retention policy.
- Perform periodic recovery tests.
- Record the application and database versions.
- Protect backup integrity and confidentiality.
- Establish recovery time and recovery point objectives.

This local backup does not provide protection
against failure or loss of the physical host
unless a separate copy is maintained elsewhere.

## 12. Verification Record

| ID | Verification | Result |
| --- | --- | --- |
| BR-001 | Application volume backup | PASS |
| BR-002 | Database volume backup | PASS |
| BR-003 | Backup archive readability | PASS through successful extraction and recovery |
| BR-004 | SHA-256 checksum generation | PASS |
| BR-005 | Separate recovery deployment | PASS |
| BR-006 | Administrator recovery | PASS |
| BR-007 | Page content recovery | PASS |
| BR-008 | Updated content recovery | PASS |
| BR-009 | User account recovery | PARTIALLY VERIFIED |

### Evidence

The recorded recovery test confirmed:

- Creation of both backup archives.
- Creation of a checksum manifest.
- Startup of separate recovery containers.
- Administrator access to the recovery instance.
- Availability of the recovered test page.
- Preservation of the updated content.
- Preservation of the current revision number.
- Preservation of custom roles, permission counts,
  and assigned-user counts.

The tester also reported returning to the
original deployment after the recovery exercise.

## 13. Limitations

- Checksum comparison output was not captured.
- Individual recovered user accounts were not
  independently inspected in the Users list.
- Recovered Editor and Viewer authentication
  was not tested.
- File attachment and image recovery were not
  independently tested.
- Complete historical revision recovery was not
  inspected.
- Cross-version database recovery was not tested.
- Backup encryption was not implemented.
- Automated backup scheduling was not implemented.
- Recovery time and recovery point objectives
  were not measured.
- The test was performed on a single local host.

The troubleshooting branches and additional
security recommendations have not all been
independently tested.

This procedure demonstrates a successful local
recovery exercise, not comprehensive disaster
recovery validation.

## 14. Related Documentation

- [Deploy BookStack with Docker](../deployment/deploy-with-docker.md)
- [Manage Users and Roles](manage-users-and-roles.md)
- [Troubleshoot Common Issues](../troubleshooting/common-issues.md)
- [Deployment Verification Log](https://github.com/MinhPhuong-hub/bookstack-technical-documentation/blob/main/quality/deployment-verification-log.md)

## 15. References

- [BookStack Backup and Restore](https://www.bookstackapp.com/docs/admin/backup-restore/)
- [BookStack Security](https://www.bookstackapp.com/docs/admin/security/)
- [Docker Volumes](https://docs.docker.com/engine/storage/volumes/)
- [LinuxServer.io BookStack Image](https://docs.linuxserver.io/images/docker-bookstack/)
- [LinuxServer.io MariaDB Image](https://docs.linuxserver.io/images/docker-mariadb/)
