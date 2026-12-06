
# Troubleshoot Common Issues

This guide helps you diagnose and resolve issues
encountered when deploying BookStack with Docker
Compose on Windows.

The documented incidents were reproduced and
resolved during hands-on deployment testing.

## Tested Environment

| Component | Version |
| --- | --- |
| BookStack | v26.09.3 |
| MariaDB | 11.8.10 |
| Docker Engine | 28.4.0 |
| Docker Compose | v2.39.4-desktop.1 |
| WSL | 2.4.13.0 |
| Operating system | Windows 10 |

The deployment uses LinuxServer.io container images.

## Quick Troubleshooting Reference

| Symptom | Possible cause | Resolution |
| --- | --- | --- |
| Virtualization support not detected | Hardware virtualization is disabled. | Enable hardware virtualization. |
| Docker CLI cannot connect to the Linux engine | Docker Engine is unavailable. | Check Docker Desktop and virtualization. |
| An unknown error occurred | Application encryption failure or another server-side error. | Inspect the application error log. |
| Unsupported cipher or incorrect key length | Invalid APP_KEY format or length. | Validate the application key. |

Always confirm the underlying cause before
applying a resolution.

## 1. Docker Desktop Cannot Start

**Issue ID:** TS-001

### Symptoms

Docker Desktop displays:

```
Virtualization support not detected
```

Running `docker info` may also return:

```
open //./pipe/dockerDesktopLinuxEngine:
The system cannot find the file specified.
```

The Docker CLI is installed, but the Docker
Engine is unavailable.

### Diagnosis

Check whether hardware virtualization is enabled:

1. Open Windows Task Manager.
2. Select the Performance tab.
3. Select CPU.
4. Check the Virtualization status.

In the tested incident, Task Manager displayed:

```
Virtualization: Disabled
Hyper-V support: Yes
```

The processor supported virtualization, but
the feature was disabled.

### Cause

Hardware virtualization was disabled in the
system firmware.

As a result, Docker Desktop could not start
its WSL 2-based Linux container environment.

### Resolution

1. Save your work.
2. Restart the computer and enter BIOS or UEFI
   settings.
3. Locate the hardware virtualization setting.
4. Enable the setting.
5. Save the firmware configuration.
6. Restart Windows.
7. Start Docker Desktop.

The firmware option may be named:

- Intel Virtualization Technology
- Intel VT-x
- AMD-V
- SVM Mode

The exact setting and navigation path depend
on the hardware manufacturer.

If Windows supports direct access to UEFI
firmware settings, you can use the following
command from an administrative terminal:

```powershell
shutdown /r /fw /t 0
```

This command immediately restarts the computer.
Save your work before running it.

If firmware access remains unavailable, consult
your computer manufacturer's documentation.

### Verification

Run:

```powershell
docker info --format '{{.ServerVersion}}'
```

The command should return the Docker Engine
server version.

In the tested environment, it returned:

```
28.4.0
```

Run a test container:

```powershell
docker run --rm hello-world
```

Expected output includes:

```
Hello from Docker!
```

Check the WSL environment:

```powershell
wsl -l -v
```

Confirm that docker-desktop uses WSL version 2.

### If the Issue Persists

If hardware virtualization is enabled but
Docker Desktop remains unavailable, check
the required Windows features.

Open PowerShell as administrator and run:

```powershell
Get-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform

Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```

Check the hypervisor startup configuration:

```powershell
bcdedit /enum | findstr -i hypervisorlaunchtype
```

If the configuration explicitly reports `Off`,
enable hypervisor startup:

```powershell
bcdedit /set hypervisorlaunchtype auto
```

Restart Windows after changing the configuration.

This command does not enable hardware
virtualization in BIOS or UEFI.

These additional diagnostic steps are based
on official Docker and Microsoft guidance.
They were not required to resolve the
recorded incident.

### Prevention

- Confirm hardware virtualization before
  deploying Docker-based applications.
- Verify Docker Engine connectivity before
  starting application containers.
- Run a test container before troubleshooting
  application-level configuration.

If virtualization repeatedly becomes disabled,
investigate the system firmware configuration.

The reason virtualization had previously
become disabled was not established during
this test.

### Incident Status

Resolved.

Docker Engine connectivity and container
execution were verified after hardware
virtualization was enabled.

## 2. BookStack Displays an Unknown Error

**Issue ID:** TS-002

### Symptoms

Both BookStack and MariaDB containers are running.

However, accessing BookStack displays:

```
An Error Occurred
An unknown error occurred
```

The login screen is unavailable.

### Diagnosis

Open PowerShell and navigate to the deployment
directory:

```powershell
cd "$HOME\bookstack-local"
```

Check container status:

```powershell
docker compose ps
```

Inspect application and database startup logs:

```powershell
docker logs --tail 80 bookstack
docker logs --tail 80 bookstack-db
```

Inspect the BookStack application error log:

```powershell
docker exec bookstack tail -n 60 /config/log/bookstack/laravel.log
```

The application error log for the tested
incident contained:

```
Unsupported cipher or incorrect key length.
```

The stack trace identified the Laravel
encryption component.

MariaDB initialization and BookStack database
migrations had completed successfully.

The evidence therefore pointed to an application
encryption problem rather than an initial
database connection failure.

### Validate the Application Key

Inspect the APP_KEY format without displaying
the secret itself:

```powershell
$key = (Get-Content .env |
    Where-Object { $_ -match '^APP_KEY=' }) -replace '^APP_KEY=', ''

Write-Host "Has base64 prefix:" ($key.StartsWith("base64:"))
Write-Host "Key length:" $key.Length
```

The tested invalid configuration returned:

```
Has base64 prefix: False
Key length: 44
```

The expected format for the Base64-encoded
32-byte key used in this deployment is:

```
Has base64 prefix: True
Key length: 51
```

The string consists of:

- A seven-character base64: prefix.
- A 44-character Base64-encoded value.

String length alone does not establish that
the key is valid.

The encoded value must also decode to the
required number of bytes.

### Cause

The configured application key contained a
Base64-encoded value without the base64: prefix.

Without this prefix, Laravel did not interpret
the value as the intended Base64-encoded
encryption key.

This resulted in an invalid encryption key
length for the configured cipher.

### Resolution

This procedure applies to the specific
missing-prefix problem identified during a
new deployment.

Do not generate or replace an existing
application encryption key without evaluating
the impact on encrypted application data.

Using the `$key` variable from the previous
diagnostic step, run:

```powershell
if ([Convert]::FromBase64String($key).Length -eq 32) {
    (Get-Content .env) -replace '^APP_KEY=.*$', "APP_KEY=base64:$key" |
        Set-Content -Encoding ASCII .env

    Write-Host "APP_KEY fixed successfully."
} else {
    Write-Host "Invalid key. Further investigation required."
}
```

Run this correction only if the prefix is
missing.

If Base64 decoding fails or the decoded value
is not 32 bytes, stop and investigate the
original key configuration.

Do not replace the key automatically on an
existing installation.

The correction preserves the original encoded
key value and database passwords.

Recreate the BookStack application container:

```powershell
docker compose up -d --no-deps --force-recreate bookstack
```

This recreates the application container
without recreating the MariaDB service or
removing persistent volumes.

### Verification

1. Check container status:

   ```powershell
   docker compose ps
   ```

2. Open a new private browser window.
3. Navigate to http://localhost:6875/login.
4. Confirm that the login screen is displayed.
5. Sign in using an authorized administrator
   account.
6. Confirm that the application dashboard loads.

For a new installation that still uses the
default administrator account, change its
default password immediately after signing in.

### Prevention

When generating an application key:

- Copy the complete generated value.
- Preserve the base64: prefix.
- Preserve trailing Base64 padding characters.
- Validate the decoded key length.
- Protect the key from unauthorized access.
- Exclude the environment file from public
  repositories.

See the deployment guide for the proposed
application key validation procedure.

### Incident Status

Resolved.

The login screen became available and
administrator authentication succeeded after
the key prefix was corrected and the
application container was recreated.

## 3. Troubleshooting Methodology

When diagnosing deployment issues, investigate
the system in dependency order.

    Host environment
         |
         v
    Docker Engine
         |
         v
    Container status
         |
         v
    Database initialization
         |
         v
    Application configuration
         |
         v
    Application access and authentication

A failure in an underlying component may
prevent dependent components from operating.

For example:

- Disabled virtualization can prevent Docker
  Engine from starting.
- An invalid application key can prevent
  BookStack from processing web requests,
  even when its container is running.

Avoid changing unrelated configuration
before identifying the failing component.

## 4. Diagnostic Command Reference

Run the following commands from the
deployment directory where applicable.

| Command | Purpose |
| --- | --- |
| `docker --version` | Check Docker CLI availability. |
| `docker compose version` | Check Docker Compose availability. |
| `docker info` | Inspect Docker client and engine information. |
| `wsl -l -v` | Inspect WSL distributions and versions. |
| `docker compose ps` | Check application and database container status. |
| `docker logs --tail 80 bookstack` | Inspect application startup output. |
| `docker logs --tail 80 bookstack-db` | Inspect database startup output. |
| `docker exec bookstack tail -n 60 /config/log/bookstack/laravel.log` | Inspect application errors. |

Container names and log paths are specific
to the deployment documented in this project.

## 5. Escalation Checklist

If an issue remains unresolved, collect
the following diagnostic information:

- Product version.
- Operating system and Docker versions.
- Exact error message.
- Steps required to reproduce the issue.
- Container status.
- Relevant application and database logs.
- Recent configuration changes.
- Troubleshooting actions already attempted.
- Expected and actual behavior.

Remove sensitive information before sharing
diagnostic files.

Do not include:

- Administrator passwords.
- Database credentials.
- Application encryption keys.
- Authentication tokens.
- Confidential application content.

## 6. Data Protection During Troubleshooting

Do not remove persistent volumes as a general
troubleshooting action.

In particular, avoid:

```powershell
docker compose down -v
```

This command can remove the named volumes
containing application and database data.

Before performing destructive recovery actions,
create and verify appropriate backups.

Do not assume that container recreation,
page revision history, or persistent volumes
provide a complete backup solution.

## 7. Verification and Limitations

Both documented incidents were encountered
and resolved during local deployment testing.

The following outcomes were verified:

- Docker Engine became available after
  hardware virtualization was enabled.
- The hello-world container executed successfully.
- The missing APP_KEY prefix was identified.
- BookStack authentication succeeded after
  the application key format was corrected.

The additional diagnostic branches were
derived from official documentation and
have not all been independently tested.

This guide is limited to the recorded local
deployment environment. It is not a
comprehensive BookStack troubleshooting guide.

## 8. Related Documentation

- [Deploy BookStack with Docker](../deployment/deploy-with-docker.md)
- [Deployment Verification Log](https://github.com/MinhPhuong-hub/bookstack-technical-documentation/blob/main/quality/deployment-verification-log.md)
- [Technical Verification Log](https://github.com/MinhPhuong-hub/bookstack-technical-documentation/blob/main/quality/verification-log.md)

## 9. References

- [Docker Desktop Troubleshooting Topics](https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/topics/)
- [Microsoft WSL Troubleshooting](https://learn.microsoft.com/en-us/windows/wsl/troubleshooting)
- [LinuxServer.io BookStack Image](https://docs.linuxserver.io/images/docker-bookstack/)
- [BookStack Administrator Documentation](https://www.bookstackapp.com/docs/admin/)
