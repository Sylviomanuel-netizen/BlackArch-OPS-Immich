![BLACKARCH OPS | Immich](<BlackArch Ops_ Immich Server Banner.png>)

<h1 align="center">BlackArch OPS | Immich</h1>
<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
  <img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=archlinux">
  <img alt="Arch Linux" src="https://img.shields.io/badge/Arch_Linux-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=archlinux">
  <img alt="Immich" src="https://img.shields.io/badge/Immich-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=immich">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=docker">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=postgresql">
  <img alt="Privacy" src="https://img.shields.io/badge/Privacy-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMmw5IDR2NmMwIDUtNCA4LTkgMTAtNS0yLTktNS05LTEwVjZ6TTggMTJsMyAzIDUtNiIvPjwvc3ZnPg%3D%3D">
</p>

[Español](README.es.md)

Independent guide to deploying and operating Immich as a private, self-hosted photo and video library on BlackArch or Arch Linux.

> **PRESERVATION FIRST:** Use a separate directory for new installations. Never overwrite a live configuration, remove database volumes or expose a private library without reviewing the consequences. Immich is not itself a complete backup strategy.

## Project at a glance

| **FIELD** | **DETAILS** |
|:---|:---|
| Platform | BlackArch / Arch Linux |
| Deployment | Docker Engine and Compose plugin |
| Access | Host-local HTTP endpoint on port 2283 |
| Storage | Persistent media and PostgreSQL data |
| Machine learning | Smart search, face processing and OCR where supported |
| Protection | Local access, private configuration, encrypted host storage and independent backups |
| Status | Installation guide and historical deployment checkpoint |

## 01 / Architecture

| **COMPONENT** | **PURPOSE** |
|:---|:---|
| Immich server | Web interface, API, uploads and background processing |
| Machine learning | Models for supported image-analysis tasks |
| PostgreSQL | Asset metadata, users and application state |
| Valkey | Cache and job coordination in the reference deployment |
| Media directory | Persistent originals and generated files |
| Encrypted host storage | At-rest protection when separately configured and locked |

Use the official Compose file for the selected release. Do not independently replace bundled database extensions, cache images or service versions without checking compatibility.

## 02 / Requirements and preflight

| **CHECK** | **COMMAND / ACTION** |
|:---|:---|
| Architecture | `uname -m` |
| Docker | `docker version` |
| Compose | `docker compose version` |
| CPU and memory | `lscpu` and `free -h` |
| Disk space | `df -h` |
| Port availability | `ss -ltn '( sport = :2283 )'` |
| Storage | Confirm writable local filesystem for database and adequate media capacity |

Review upstream requirements before proceeding. Immich recommends at least 6 GB of RAM for smooth operation; other workloads and machine-learning models can raise demand.

If Docker is absent, follow the [ArchWiki Docker guide](https://wiki.archlinux.org/title/Docker) and install Engine and Compose using the supported package workflow. Docker socket access is effectively privileged; do not grant it casually.

## 03 / New installation

The following steps are for a **new, empty deployment directory**. Existing libraries require a separate migration plan.

```bash
umask 077
mkdir -p "$HOME/Services/immich-new"
cd "$HOME/Services/immich-new"
```

Obtain the matching `docker-compose.yml` and example environment file from the [official installation instructions](https://docs.immich.app/install/docker-compose/) for the chosen stable release. Save the environment file as `.env`. Review both files before starting containers.

| **VARIABLE** | **CONFIGURATION** |
|:---|:---|
| UPLOAD_LOCATION | Dedicated media directory, e.g. `./library` |
| DB_DATA_LOCATION | Dedicated local database directory, e.g. `./postgres` |
| IMMICH_VERSION | Supported release selected from upstream |
| DB_PASSWORD | Unique strong secret compatible with upstream requirements |
| DB_USERNAME / DB_DATABASE_NAME | Keep consistent with the selected Compose file |
| TZ | Your chosen time zone, if required |

Protect `.env` with `chmod 600 .env`. Do not commit it.

In the official Compose file, replace the Immich server's published port mapping with the following local-only mapping, retaining the rest of the release-specific configuration:

```yaml
ports:
  - "127.0.0.1:2283:2283"
```

Check for other published ports and keep Docker's network protections intact. Binding to loopback is not a replacement for an access-control review, especially on older Docker versions.

From the new deployment directory:

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
ss -ltn '( sport = :2283 )'
curl --noproxy '*' --fail --silent --show-error \
  --output /dev/null --write-out 'HTTP %{http_code}\n' \
  http://127.0.0.1:2283/
```

Open `http://127.0.0.1:2283` on the host and establish the administrator account. This local-only layout does not provide direct phone or LAN access. An HTTP response verifies reachability, not database integrity or backup completeness.

## 04 / Operational controls

Run these commands from the correct deployment directory and only after confirming the Compose project identity.

| **OPERATION** | **COMMAND** |
|:---|:---|
| Inspect services | `docker compose ps` |
| Start or resume | `docker compose up -d` |
| Stop without removing containers | `docker compose stop` |
| Inspect resource use | `docker stats --no-stream` |
| Review recent service logs | `docker compose logs --tail=50 immich-server` |
| Validate configuration | `docker compose config --quiet` |

Avoid volume-deleting commands. Logs may contain private information; review locally and redact before sharing. Do not restart unrelated Docker services.

## 05 / Machine learning and privacy

| **FEATURE** | **GUIDANCE** |
|:---|:---|
| Smart search | Review the model and language support |
| Facial recognition | Enable only if appropriate for the privacy expectations of people in the library |
| OCR | Verify support in the selected release; recognized text may be sensitive |
| Job queue | Monitor resource usage and adjust concurrency conservatively |
| Remote ML | Keep disabled unless explicitly needed; remote processing changes the privacy boundary |
| Hardware acceleration | Follow release-specific guidance and verify compatibility |

Configure these features from the administration settings. Test with non-sensitive sample media first. Do not assume every model or acceleration option is available on every version.

## 06 / Storage, security and backup

| **CONTROL** | **RECOMMENDATION** |
|:---|:---|
| Network | Loopback-only by default; separately design and authorize remote access |
| Accounts | Strong unique credentials, minimum necessary privileges |
| Secrets | Restricted environment files; never publish secrets or live configuration |
| At-rest encryption | Use separately configured LUKS or equivalent encrypted storage |
| Media backup | Preserve original files and required application-managed directories |
| Database backup | Use Immich's supported database backup workflow |
| Configuration | Preserve the matching Compose and environment files securely |
| Recovery | Test the documented restore process in an independent instance |

Database and media backups are both necessary. Database files copied from a running instance may be inconsistent. Follow the [official backup and restore guide](https://docs.immich.app/administration/backup-and-restore/) for your release. Encrypted storage is not native end-to-end encryption and does not protect against a compromised running host.

## 07 / Updates and recovery

| **PHASE** | **ACTION** |
|:---|:---|
| Prepare | Record current version, review release notes and migration requirements |
| Backup | Verify recoverable database and media backups |
| Update | Follow upstream release-specific instructions |
| Validate | Check containers, login, sample media and job processing |
| Regression | Preserve evidence; use supported recovery rather than an assumed image downgrade |

## 08 / Historical BLACKARCH OPS deployment

| **COMPONENT** | **LAST RECORDED CHECKPOINT** |
|:---|:---|
| Immich server | Version 3.3.5, previously reported healthy |
| Machine learning | v3, previously reported healthy |
| PostgreSQL | Major version 14, previously reported healthy |
| Valkey | Major version 9, previously reported healthy |
| Access | Localhost port 2283 |
| Smart search / face processing / OCR | Previously reported configured |
| Disaster recovery | Full restore test not verified |

The table describes a historical private deployment, not a current upstream release recommendation or a newly reproduced installation. No private photographs, databases, credentials or live configuration are distributed.

## 09 / Troubleshooting

| **SYMPTOM** | **RESPONSE** |
|:---|:---|
| Cannot connect | Check server status, port mapping and host listener |
| Database unhealthy | Inspect local logs and storage; do not delete data or recreate volumes |
| Upload errors | Verify disk space, path ownership and supported configuration |
| ML jobs fail | Check worker health, memory and model compatibility |
| Update fails | Stop further changes and consult release-specific recovery guidance |
| Remote client cannot connect | Expected under loopback-only access; review an authorized remote-access design separately |

## References and independence

[Immich installation](https://docs.immich.app/install/docker-compose/) · [Requirements](https://docs.immich.app/install/requirements/) · [Environment variables](https://docs.immich.app/install/environment-variables/) · [Backup and restore](https://docs.immich.app/administration/backup-and-restore/) · [Search](https://docs.immich.app/features/searching/) · [System settings](https://docs.immich.app/administration/system-settings/) · [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)

See [Security](SECURITY.md) and [Changelog](CHANGELOG.md). This independent guide is not affiliated with Immich, BlackArch or Arch Linux.

**BLACKARCH OPS | Host. Protect. Preserve.**

[BLACKARCH OPS profile](https://github.com/Sylviomanuel-netizen) · [LUKS Encryption](https://github.com/Sylviomanuel-netizen/BlackArch-LUKS-Encryption) · [BlackArch Installation](https://github.com/Sylviomanuel-netizen/BlackArch-Installation-Guide) · [SimpleX](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-SimpleX) · [Versión en español](README.es.md)
