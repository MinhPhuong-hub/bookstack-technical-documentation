
# BookStack Technical Documentation

![Documentation Build](https://github.com/MinhPhuong-hub/bookstack-technical-documentation/actions/workflows/docs.yml/badge.svg)
![English](https://img.shields.io/badge/Language-English-blue)
![Vietnamese](https://img.shields.io/badge/Language-Vietnamese-red)
![Documentation](https://img.shields.io/badge/Approach-Docs--as--Code-purple)
![BookStack](https://img.shields.io/badge/BookStack-v26.09.3-green)

An independent technical writing portfolio demonstrating
software documentation, hands-on technical verification,
English–Vietnamese translation, and automated
documentation publishing.

**Author:** Dao Minh Phuong

**[View Documentation Website](https://minhphuong-hub.github.io/bookstack-technical-documentation/)**

## Project Overview

This project develops practical, task-oriented
documentation for BookStack, an open-source
knowledge management platform.

The project demonstrates an end-to-end
documentation workflow, from audience analysis
and product research to technical verification,
writing, translation, review, and automated
website publishing.

## Project Deliverables

| Deliverable | Quantity |
| --- | ---: |
| English technical documents | 10 |
| Vietnamese translations | 3 |
| Bilingual terminology glossary | 1 |
| Documentation style guide | 1 |
| Technical verification logs | 2 |
| Preliminary documentation review report | 1 |
| Documentation website | 1 |
| Automated documentation workflow | 1 |

## Documentation Samples

### User Documentation

| Document | Skills demonstrated |
| --- | --- |
| [Getting Started](docs/getting-started/getting-started.md) | Product introduction and user onboarding |
| [Create and Organize Content](docs/user-guide/create-and-organize-content.md) | Task-oriented procedural writing |
| [Edit and Restore Page Revisions](docs/user-guide/edit-and-restore-page-revisions.md) | Workflow explanation and technical verification |
| [Search Content](docs/user-guide/search-content.md) | Feature documentation and retrieval guidance |

### Administration and Technical Documentation

| Document | Skills demonstrated |
| --- | --- |
| [Manage Users and Roles](docs/administration/manage-users-and-roles.md) | Authentication, authorization, and RBAC |
| [Configure Department Access Permissions](docs/administration/configure-department-access-permissions.md) | Content-level access control documentation |
| [Deploy BookStack with Docker](docs/deployment/deploy-with-docker.md) | Docker, YAML, PowerShell, and database configuration |
| [Back Up and Restore BookStack](docs/administration/backup-and-restore.md) | Backup procedures, recovery, and data integrity |
| [Troubleshoot Common Issues](docs/troubleshooting/common-issues.md) | Technical diagnosis and problem resolution |
| [Release Notes v26.09.3](docs/release-notes/v26.09.3.md) | Release documentation and user impact analysis |

## English–Vietnamese Documentation

Selected documents are available in both English
and Vietnamese.

| Document | English | Vietnamese |
| --- | --- | --- |
| Page revision management | [EN](docs/user-guide/edit-and-restore-page-revisions.md) | [VI](docs/vi/user-guide/edit-and-restore-page-revisions.md) |
| Docker deployment | [EN](docs/deployment/deploy-with-docker.md) | [VI](docs/vi/deployment/deploy-with-docker.md) |
| Release notes | [EN](docs/release-notes/v26.09.3.md) | [VI](docs/vi/release-notes/v26.09.3.md) |

Translation consistency is supported by:

- [English–Vietnamese Terminology Glossary](docs/reference/bilingual-glossary.md)
- [Documentation Style Guide](docs/reference/style-guide.md)

The translation conventions preserve technical
meaning, interface labels, commands, configuration
values, warnings, and verification limitations.

## Hands-on Technical Verification

Selected workflows were tested using the
public BookStack demo and a local Docker deployment.

### Local Test Environment

| Component | Version |
| --- | --- |
| BookStack | v26.09.3 |
| MariaDB | 11.8.10 |
| Docker Engine | 28.4.0 |
| Docker Compose | v2.39.4-desktop.1 |
| Operating system | Windows 10 |

### Verified Scenarios

- Creating and organizing documentation content.
- Editing and restoring page revisions.
- Searching by page title and content.
- Deploying BookStack and MariaDB with Docker Compose.
- Configuring user accounts and custom roles.
- Verifying selected permitted and restricted actions.
- Diagnosing application startup errors.
- Verifying persistent data storage.
- Creating physical backups of Docker volumes.
- Restoring application and database data into a
  separate recovery instance.

### Troubleshooting Experience

Two deployment issues were reproduced,
investigated, resolved, and documented:

| Issue | Resolution |
| --- | --- |
| Docker virtualization support unavailable | Enabled hardware virtualization and verified Docker Engine operation. |
| Invalid application encryption key format | Diagnosed the Laravel error, corrected the missing Base64 prefix, and recreated the application container. |

### Verification Records

- [Technical Verification Log](quality/verification-log.md)
- [Deployment Verification Log](quality/deployment-verification-log.md)
- [Documentation Review Report](quality/documentation-review-report.md)

## Documentation Workflow

The project follows an evidence-oriented
documentation process:

1. Identify target audiences and user tasks.
2. Research authoritative product documentation.
3. Explore product features.
4. Execute selected technical verification scenarios.
5. Record observed behavior and technical limitations.
6. Draft task-oriented documentation with AI assistance.
7. Establish terminology and writing standards.
8. Produce selected Vietnamese translations.
9. Conduct preliminary technical and editorial review.
10. Build and publish the documentation website.
11. Maintain documentation through Git version control.

### Research and Planning

- [Audience Analysis](research/audience-analysis.md)
- [Documentation Plan](research/documentation-plan.md)
- [Documentation Friction Log](research/friction-log.md)

## Docs-as-Code and CI/CD

Documentation is maintained as Markdown files
under Git version control.

The website uses Material for MkDocs.

GitHub Actions automates documentation builds
and deployment to GitHub Pages.

    Markdown Documentation
            |
            v
       Git Commit
            |
            v
      GitHub Actions
            |
            v
      MkDocs Strict Build
            |
            v
       GitHub Pages

The publishing workflow includes dependency
installation, strict build validation, artifact
generation, and website deployment.

## Skills Demonstrated

| Technical writing | Technical knowledge |
| --- | --- |
| User guides | Docker and Docker Compose |
| Administration manuals | Relational databases |
| Release notes | Authentication and authorization |
| Troubleshooting guides | Role-based access control |
| Audience and task analysis | Environment variables |
| Technical verification | Persistent storage |
| Editorial review | Backup and recovery |
| English–Vietnamese translation | Application configuration |
| Terminology management | Technical log analysis |
| Documentation standards | Git and GitHub |
| Docs-as-Code | CI/CD and static site generation |

## Build the Documentation Locally

Prerequisites:

- Git.
- A compatible Python installation.
- Internet access for dependency installation.

Clone the repository:

```bash
git clone https://github.com/MinhPhuong-hub/bookstack-technical-documentation.git
cd bookstack-technical-documentation
```

Install the documentation dependencies:

```bash
python -m pip install -r requirements.txt
```

Validate and build the documentation:

```bash
python -m mkdocs build --strict
```

Start the local documentation server:

```bash
python -m mkdocs serve
```

Open the local address displayed in the terminal.

## Verification Limitations

This portfolio distinguishes observed product
behavior from source-based and proposed procedures.

The following activities remain outside the
completed verification scope:

- Comprehensive security regression testing.
- Production deployment validation.
- Department-specific permission enforcement tests.
- Independent SME review.
- External usability testing.
- Independent bilingual review.

Detailed limitations are recorded in the
individual documents.

## Methodological References

The documentation approach is informed by:

- Docs for Developers: An Engineer's Field Guide
  to Technical Writing, Second Edition.
- Developing Quality Technical Information:
  A Handbook for Writers and Editors, Second Edition.
- Official BookStack documentation.
- Docker and LinuxServer.io documentation.

## Project Status

Core documentation, selected technical verification,
bilingual samples, terminology standards, and
documentation publishing workflow have been developed.

The project remains open to documentation
improvements and further verification.

## About the Author

**Dao Minh Phuong**

Technical writing portfolio focused on software
documentation, technical research, product verification,
bilingual documentation, and Docs-as-Code workflows.

[GitHub Profile](https://github.com/MinhPhuong-hub)

## Disclaimer

This is an independent portfolio project.

It is not affiliated with, endorsed by, or published
by the official BookStack project.

For authoritative product information, visit the
[official BookStack documentation](https://www.bookstackapp.com/docs/).
