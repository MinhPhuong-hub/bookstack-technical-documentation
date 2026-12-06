
# Deployment Verification Log

## 1. Purpose

This log records the local deployment, technical
verification, and troubleshooting of BookStack
using Docker Compose.

## 2. Test Environment

| Component | Version |
| --- | --- |
| BookStack | v26.09.3 |
| MariaDB | 11.8.10 |
| MariaDB image release | 11.8.10-r0-ls243 |
| Docker Engine | 28.4.0 |
| Docker Compose | v2.39.4-desktop.1 |
| WSL | 2.4.13.0 |
| Windows | 10.0.19045.6456 |
| Processor | Intel Core i5-7300HQ |
| RAM | 16 GB |
| Browser | Google Chrome |
| Test date | December 7, 2026 (UTC+7) |

## 3. Deployment Architecture

The deployment consists of two containers managed
by Docker Compose.

| Component | Configuration |
| --- | --- |
| Application container | bookstack |
| Database container | bookstack-db |
| Database service | mariadb |
| Application URL | http://localhost:6875 |
| Host port binding | 127.0.0.1:6875 |
| Application volume | bookstack_data |
| Database volume | mariadb_data |
| Database port | 3306 |
| Authentication | Local BookStack account |

The database port is not published to the host.

Sensitive configuration values are stored locally
in an environment file and are excluded from
public documentation.

## 4. Image Identification

The initial deployment used the latest tags
available at the time of testing.

The following repository digests were subsequently
recorded to identify the tested images.

### BookStack

    lscr.io/linuxserver/bookstack@sha256:b78cfdc9035b4edc0195901fdf655591ddfce7245ebd5e282af5fdbef2fe1220

### MariaDB

    lscr.io/linuxserver/mariadb@sha256:86d717f66b8319b6505aaf7864aac806959f2689a2aba70c85639a073eb6c5e7

## 5. Verification Results

| ID | Verification | Observed result | Status |
| --- | --- | --- | --- |
| DV-001 | Docker CLI availability | Docker version is displayed. | PASS |
| DV-002 | Docker Compose availability | Compose version is displayed. | PASS |
| DV-003 | WSL 2 availability | docker-desktop runs under WSL 2. | PASS |
| DV-004 | Hardware virtualization | Virtualization was initially disabled and subsequently enabled. | PASS AFTER FIX |
| DV-005 | Docker Engine connectivity | Server version 28.4.0 is returned. | PASS |
| DV-006 | Container execution | hello-world image is downloaded and executed. | PASS |
| DV-007 | MariaDB initialization | Database setup completes successfully. | PASS |
| DV-008 | Database migrations | BookStack migrations complete successfully. | PASS |
| DV-009 | Application container status | BookStack container reports Up. | PASS |
| DV-010 | Database container status | MariaDB container reports Up. | PASS |
| DV-011 | Local application access | BookStack responds at localhost:6875. | PASS |
| DV-012 | Application encryption | Login screen becomes available after APP_KEY correction. | PASS AFTER FIX |
| DV-013 | Administrator authentication | Admin successfully accesses the application. | PASS |
| DV-014 | Product version | Settings displays BookStack v26.09.3. | PASS |
| DV-015 | Direct page creation within a book | A page exists directly within a book without a chapter. | PASS |
| DV-016 | Data persistence | Test page remains available after container recreation, as confirmed by the tester. | PASS |
| DV-017 | Default password change | Administrator password change confirmed by the tester. | PASS |
| DV-018 | Public access setting | Allow public access is unchecked. | PASS |
| DV-019 | Image identification | Repository digests recorded for both images. | PASS |

## 6. Troubleshooting Records

### TS-001: Virtualization Support Not Detected

**Symptoms**

- Docker Desktop displays:
  "Virtualization support not detected".
- Docker Engine is unavailable.
- Docker CLI cannot connect to the Linux engine.

**Diagnostic evidence**

Windows Task Manager reports:

- Virtualization: Disabled
- Hyper-V support: Yes

**Identified cause**

Hardware virtualization was disabled.

**Resolution**

Hardware virtualization was enabled in the
system firmware.

**Verification**

- Docker Engine reports server version 28.4.0.
- The hello-world container executes successfully.
- docker-desktop runs under WSL 2.

**Status:** Resolved.

The underlying reason why virtualization had
previously become disabled was not established.

### TS-002: Invalid Application Encryption Key

**Symptoms**

BookStack displays:

    An Error Occurred
    An unknown error occurred

The login screen is unavailable.

**Diagnostic evidence**

The application error log reports:

    Unsupported cipher or incorrect key length.

Inspection of the local APP_KEY reveals:

- Base64 prefix present: False
- Key string length: 44 characters

**Identified cause**

The Base64-encoded application key was missing
the required base64: prefix.

**Resolution**

The existing Base64 value was corrected by
restoring the prefix.

The application container was recreated without
removing the database or persistent volumes.

**Verification**

- The login screen becomes available.
- Administrator authentication succeeds.
- The application dashboard loads successfully.

**Status:** Resolved.

No application key or database password is
included in this log.

## 7. Data Persistence Test

### Objective

Verify that page content remains available after
the application and database containers are
removed and recreated while preserving volumes.

### Test Data

| Field | Value |
| --- | --- |
| Book | Deployment Verification |
| Page | Persistence Test |
| Revision | 1 |
| Content | This page verifies persistent storage in the BookStack Docker deployment. |

### Procedure

1. Create the test book.
2. Create the test page directly within the book.
3. Save the page.
4. Remove the containers without removing volumes.
5. Recreate the containers.
6. Access the BookStack instance.
7. Open the test page.

### Result

The tester confirmed that the page remained
available after container recreation.

**Status:** PASS.

This test demonstrates page data persistence.
It does not independently verify file attachment
persistence or backup and recovery.

## 8. Evidence Inventory

The following evidence was collected during
deployment and verification:

- Docker and WSL command output.
- Docker Desktop virtualization error.
- Task Manager virtualization status.
- Successful hello-world execution.
- BookStack initialization logs.
- MariaDB initialization logs.
- Application encryption error log.
- APP_KEY format diagnostic output.
- Successful login screen.
- Authenticated administrator dashboard.
- System version information.
- Container status output.
- Persistence Test page screenshot.
- Tester confirmation of data persistence.
- Tester confirmation of password change.
- Repository digest output.

Screenshots and sanitized logs may be organized
and linked separately.

## 9. Verification Summary

| Status | Count |
| --- | ---: |
| PASS | 17 |
| PASS AFTER FIX | 2 |
| Unresolved failures | 0 |
| Total verification checks | 19 |
| Resolved troubleshooting cases | 2 |

## 10. Limitations

- Testing was performed on a single Windows machine.
- The deployment is intended for local testing.
- Production security and performance were not tested.
- HTTPS configuration was not tested.
- Backup and recovery have not yet been verified.
- Role-based access control requires further testing.
- Data persistence and password change results include
  tester-reported confirmation.
- Reproduction using digest-pinned images has not
  been independently tested.

## 11. Documentation Impact

The results support the development of:

- Deploy BookStack with Docker.
- Troubleshoot Common Issues.
- Manage Users and Roles.
- Configure Department Access Permissions.
- Back Up and Restore BookStack.

Administration and recovery procedures require
additional technical verification before publication.
