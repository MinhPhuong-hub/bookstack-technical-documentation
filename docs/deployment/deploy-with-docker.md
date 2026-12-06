

[Tiếng Việt](../vi/deployment/deploy-with-docker.md)
# Deploy BookStack with Docker

This guide shows you how to deploy a local BookStack
instance with MariaDB using Docker Compose on Windows.

By completing this guide, you will have a running
BookStack instance with persistent storage and
local administrator access.

> This deployment is intended for local development,
> documentation testing, and evaluation.
> It is not a production deployment guide.

## 1. Prerequisites

Before you begin, make sure you have:

- A Windows computer compatible with Docker Desktop.
- Hardware virtualization enabled.
- Docker Desktop configured to use Linux containers.
- WSL 2.
- Docker Compose.
- Windows PowerShell.
- An internet connection to download container images.
- Host port 6875 available.

### Tested Environment

| Component | Version |
| --- | --- |
| BookStack | v26.09.3 |
| MariaDB | 11.8.10 |
| Docker Engine | 28.4.0 |
| Docker Compose | v2.39.4-desktop.1 |
| WSL | 2.4.13.0 |
| Windows | 10.0.19045.6456 |

The tested deployment used LinuxServer.io
community-maintained container images.

## 2. Deployment Architecture

The deployment consists of two services:

- BookStack: The web application.
- MariaDB: The relational database.

Docker Compose manages the services, networking,
and persistent volumes.

    Windows Host
    |
    | http://localhost:6875
    |
    Docker Compose Network
    |
    +-- BookStack (port 80)
    |   |
    |   +-- bookstack_data
    |   |
    |   +-- Database connection
    |       |
    +-- MariaDB (port 3306)
        |
        +-- mariadb_data

The application is published on the host's
loopback address.

The database port is not published to the host.

## 3. Verify Docker Availability

Open PowerShell and run:

```powershell
docker --version
docker compose version
wsl -l -v
docker info --format '{{.ServerVersion}}'
```

Verify that Docker Engine returns a server version
and that docker-desktop uses WSL 2.

Run a test container:

```powershell
docker run --rm hello-world
```

Expected output includes:

```text
Hello from Docker!
This message shows that your installation appears
to be working correctly.
```

If Docker Engine is unavailable, resolve the issue
before proceeding.

## 4. Create the Deployment Directory

Create a dedicated working directory:

```powershell
mkdir "$HOME\bookstack-local"
cd "$HOME\bookstack-local"
```

This guide assumes a new deployment.

If the directory already contains an existing
BookStack deployment, do not overwrite its
configuration or environment files.

Keep sensitive configuration outside public
Git repositories.

## 5. Configure Environment Variables

### 5.1. Generate the Application Key

Generate an application encryption key using
the BookStack container image:

```powershell
docker run -it --rm --entrypoint /bin/bash lscr.io/linuxserver/bookstack:latest appkey
```

Copy the generated key, including the `base64:`
prefix and any trailing padding characters.

BookStack uses the application key for encryption
and related application security functions.

### 5.2. Create the Environment File

The following PowerShell commands validate the
application key and generate database passwords.

Run them only when creating a new deployment.

```powershell
if (Test-Path .env) {
    throw "An environment file already exists. Do not overwrite it."
}

$appKey = (Read-Host "Enter BookStack APP_KEY").Trim()

if (-not $appKey.StartsWith("base64:")) {
    throw "APP_KEY must include the base64: prefix."
}

$keyBytes = [Convert]::FromBase64String(
    $appKey.Substring(7)
)

if ($keyBytes.Length -ne 32) {
    throw "APP_KEY must decode to 32 bytes."
}

$dbPassword = [guid]::NewGuid().ToString("N")
$rootPassword = [guid]::NewGuid().ToString("N")

@"
APP_KEY=$appKey
DB_PASSWORD=$dbPassword
DB_ROOT_PASSWORD=$rootPassword
"@ | Set-Content -Encoding ASCII .env
```

The `.env` file contains:

| Variable | Purpose |
| --- | --- |
| APP_KEY | Application encryption key. |
| DB_PASSWORD | Password for the application database user. |
| DB_ROOT_PASSWORD | MariaDB root password. |

Do not commit this file to a public repository.

Preserve the application key securely. Changing
it on an existing installation may affect
encrypted application data.

## 6. Create the Docker Compose Configuration

Create a file named `compose.yaml`:

```powershell
notepad compose.yaml
```

Add the following configuration:

```yaml
services:
  bookstack:
    image: lscr.io/linuxserver/bookstack:latest
    container_name: bookstack
    environment:
      PUID: 1000
      PGID: 1000
      TZ: Asia/Ho_Chi_Minh
      APP_URL: http://localhost:6875
      APP_KEY: ${APP_KEY}
      DB_HOST: mariadb
      DB_PORT: 3306
      DB_USERNAME: bookstack
      DB_PASSWORD: ${DB_PASSWORD}
      DB_DATABASE: bookstack
    volumes:
      - bookstack_data:/config
    ports:
      - "127.0.0.1:6875:80"
    depends_on:
      - mariadb
    restart: unless-stopped

  mariadb:
    image: lscr.io/linuxserver/mariadb:latest
    container_name: bookstack-db
    environment:
      PUID: 1000
      PGID: 1000
      TZ: Asia/Ho_Chi_Minh
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: bookstack
      MYSQL_USER: bookstack
      MYSQL_PASSWORD: ${DB_PASSWORD}
    volumes:
      - mariadb_data:/config
    restart: unless-stopped

volumes:
  bookstack_data:
  mariadb_data:
```

Save and close the file.

### Configuration Reference

| Setting | Description |
| --- | --- |
| APP_URL | URL used to access BookStack. |
| APP_KEY | Application encryption key. |
| DB_HOST | Database service hostname on the Compose network. |
| DB_PORT | Internal database port. |
| DB_USERNAME | Database account used by BookStack. |
| DB_PASSWORD | Password for the application database account. |
| DB_DATABASE | Database name used by BookStack. |
| PUID | Linux user ID used by the container image. |
| PGID | Linux group ID used by the container image. |
| TZ | Container time zone. |
| ports | Maps the host port to the application container. |
| volumes | Preserves data outside the container lifecycle. |
| depends_on | Defines service startup order. |
| restart | Defines container restart behavior. |

The `depends_on` setting defines startup order
but does not guarantee that MariaDB is ready
to accept connections.

## 7. Deploy the Services

Validate the Compose configuration:

```powershell
docker compose config --quiet
```

If validation succeeds, start the services:

```powershell
docker compose up -d
```

Docker downloads the required images, creates
the containers and volumes, and starts both
services.

Check their status:

```powershell
docker compose ps
```

Expected service information:

| Container | Expected status | Port |
| --- | --- | --- |
| bookstack | Up | 127.0.0.1:6875->80/tcp |
| bookstack-db | Up | 3306/tcp |

A running container does not necessarily mean
that the application is ready.

Inspect the startup logs:

```powershell
docker logs --tail 80 bookstack
docker logs --tail 80 bookstack-db
```

During initial deployment, MariaDB initializes
its database and BookStack runs database migrations.

Confirm that initialization completes without
unresolved errors before accessing the application.

## 8. Access BookStack

Open the following URL in a web browser:

http://localhost:6875

For a new installation using the selected image,
use the default administrator credentials:

| Field | Value |
| --- | --- |
| Email | admin@admin.com |
| Password | password |

After signing in:

1. Open your account settings.
2. Change the default administrator password.
3. Save the change.
4. Confirm that you can sign in using the new
   password.

Do not continue using the default password.

Open BookStack Settings to identify the installed
application version.

## 9. Verify the Deployment

Confirm the following conditions:

- Docker Engine is available.
- Both containers are running.
- Database initialization has completed.
- BookStack database migrations have completed.
- The application is accessible at localhost:6875.
- Administrator authentication succeeds.
- The default administrator password has been changed.

### Verify Data Persistence

Create a test book and page:

| Field | Value |
| --- | --- |
| Book name | Deployment Verification |
| Page title | Persistence Test |
| Page content | This page verifies persistent storage in the BookStack Docker deployment. |

Save the page.

For a local test instance, remove and recreate
the containers:

```powershell
docker compose down
docker compose up -d
docker compose ps
```

> WARNING: Do not add the `-v` option to
> `docker compose down`. It removes the named
> volumes declared in the Compose configuration
> and can destroy application and database data.

After the services initialize:

1. Open http://localhost:6875.
2. Sign in using your administrator account.
3. Open the Deployment Verification book.
4. Open the Persistence Test page.
5. Confirm that the original content remains.

If the page is still available, page data has
persisted across container recreation.

This test does not replace backup and recovery
testing.

## 10. Manage the Deployment

Run the following commands from the deployment
directory.

### Stop the Services

```powershell
docker compose stop
```

### Start Existing Services

```powershell
docker compose start
```

### Restart the Services

```powershell
docker compose restart
```

### Check Container Status

```powershell
docker compose ps
```

### View Application Logs

```powershell
docker logs --tail 80 bookstack
```

### View Database Logs

```powershell
docker logs --tail 80 bookstack-db
```

### Remove Containers Without Removing Volumes

```powershell
docker compose down
```

### Recreate the Application Container

After changing application environment variables:

```powershell
docker compose up -d --no-deps --force-recreate bookstack
```

A container restart alone does not apply changes
to Compose environment variables.

Changing MariaDB initialization variables after
the database has been initialized does not
automatically update existing database credentials.

## 11. Troubleshooting

### Docker Desktop Reports Missing Virtualization Support

**Symptom**

Docker Desktop displays:

```text
Virtualization support not detected
```

**Diagnosis**

Open Windows Task Manager and navigate to
Performance > CPU.

Check the Virtualization status.

**Resolution**

If virtualization is disabled, enable the
appropriate hardware virtualization setting
in your system firmware.

Restart Windows and Docker Desktop.

**Verification**

```powershell
docker info --format '{{.ServerVersion}}'
docker run --rm hello-world
```

If the test container executes successfully,
Docker Engine is operational.

### BookStack Displays an Unknown Error

**Symptom**

The browser displays:

```text
An unknown error occurred
```

**Diagnosis**

Inspect the application error log:

```powershell
docker exec bookstack tail -n 60 /config/log/bookstack/laravel.log
```

If the log contains:

```text
Unsupported cipher or incorrect key length
```

check the application key format without
displaying the key itself:

```powershell
$key = (Get-Content .env |
    Where-Object { $_ -match '^APP_KEY=' }) -replace '^APP_KEY=', ''

Write-Host "Has base64 prefix:" ($key.StartsWith("base64:"))
Write-Host "Key length:" $key.Length
```

For the Base64-encoded 32-byte key used in this
deployment, the expected string length is
51 characters, including the prefix.

The tested failure involved a 44-character
Base64 value without the required prefix.

**Resolution**

For a newly deployed instance affected by this
specific error, confirm that the existing value
decodes to 32 bytes before restoring its
missing prefix.

Recreate the BookStack container:

```powershell
docker compose up -d --no-deps --force-recreate bookstack
```

**Verification**

Open BookStack and confirm that the login screen
and administrator authentication work correctly.

Do not replace the application key of an existing
installation without evaluating the consequences
for encrypted data.

### The Database Connection Fails

Check the following configuration values:

- DB_HOST matches the MariaDB service name.
- DB_PORT matches the internal database port.
- The database names match.
- The database usernames match.
- The database passwords match.
- The MariaDB container has finished initialization.

Inspect both container logs to identify the
specific database connection error.

This diagnostic scenario was not encountered
during the recorded deployment.

## 12. Reproduce the Tested Image Versions

The original deployment used the latest image
tags available on December 7, 2026.

Because the latest tag can change, record the
repository digest of each deployed image:

```powershell
docker image inspect lscr.io/linuxserver/bookstack:latest --format '{{json .RepoDigests}}'

docker image inspect lscr.io/linuxserver/mariadb:latest --format '{{json .RepoDigests}}'
```

The tested image references are:

**BookStack**

```text
lscr.io/linuxserver/bookstack@sha256:b78cfdc9035b4edc0195901fdf655591ddfce7245ebd5e282af5fdbef2fe1220
```

**MariaDB**

```text
lscr.io/linuxserver/mariadb@sha256:86d717f66b8319b6505aaf7864aac806959f2689a2aba70c85639a073eb6c5e7
```

To target these specific images, replace the
corresponding image values in compose.yaml with
the recorded digest references.

Reproduction using these digest-pinned references
has not been independently tested.

Digest pinning improves image reproducibility
but does not automatically provide security updates.

## 13. Security Considerations

For this local deployment:

- Change the default administrator password.
- Protect the application key.
- Protect database credentials.
- Exclude .env from public repositories.
- Keep the database port unpublished.
- Restrict application access to localhost.
- Disable public access unless explicitly required.
- Preserve backups of application and database data.

Before using BookStack in production, evaluate:

- HTTPS and reverse proxy configuration.
- Network access restrictions.
- Authentication requirements.
- Role-based access control.
- Secret management.
- Backup and disaster recovery.
- Security updates and maintenance.
- Monitoring and logging.

These production requirements are outside the
scope of this guide.

## 14. Verification and Limitations

The deployment was manually tested on Windows
using BookStack v26.09.3 and MariaDB 11.8.10.

The following outcomes were verified:

- Docker container execution.
- Application and database initialization.
- Local application access.
- Administrator authentication.
- Resolution of an application encryption error.
- Page data persistence across container recreation.

The guide includes an additional application key
validation step to prevent the configuration
error encountered during testing.

This revised validation procedure requires
a separate execution check.

Production deployment, HTTPS, and comprehensive
security testing have not been verified.

Backup and recovery were not tested as part of
the original deployment procedure.

A separate recovery exercise subsequently confirmed
that application and database backups could be
restored into an isolated recovery instance.

See [Back Up and Restore BookStack](../administration/backup-and-restore.md)
for the procedure, verification results, and limitations.

See the [Deployment Verification Log](https://github.com/MinhPhuong-hub/bookstack-technical-documentation/blob/main/quality/deployment-verification-log.md)
for the recorded test environment, results,
and troubleshooting evidence.

## 15. References

- [BookStack Installation Documentation](https://www.bookstackapp.com/docs/admin/installation/)
- [LinuxServer.io BookStack Image](https://docs.linuxserver.io/images/docker-bookstack/)
- [LinuxServer.io MariaDB Image](https://docs.linuxserver.io/images/docker-mariadb/)
- [Docker Desktop Installation on Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Docker Compose CLI Reference](https://docs.docker.com/reference/cli/docker/compose/)
