# Docker Infrastructure Setup & Deployment Documentation

## 1. Overview

The application infrastructure runs on an Azure Ubuntu VM using Docker Compose.

The setup supports two independent environments:

| Environment | Purpose |
|------------|---------|
| Staging | Automatically updated when changes are merged into `main` |
| Pre-production | Automatically updated when a semantic version release (`vX.Y.Z`) is published |

---

## Technology Stack

| Component | Purpose |
|------------|---------|
| Azure VM | Hosting infrastructure |
| Ubuntu | Operating system |
| Docker Engine | Container runtime |
| Docker Compose | Container orchestration |
| Azure Container Registry (ACR) | Docker image registry |
| GitHub Actions | CI/CD pipelines |
| Caddy | Reverse proxy and HTTPS |
| Watchtower | Automatic container updates |
| PostgreSQL | Database |
| Strapi | CMS backend |
| Azurite | Azure Blob Storage emulator (CMS media storage) |
| NGINX | Frontend static asset server |

---

# 2. Infrastructure Repository

Infrastructure configuration is maintained separately from the frontend and CMS repositories.

Directory structure:

```text
kiel-sealevel-infra/
│
├── README.md
├── .env                  (not versioned, exists only on the VM, see section 18)
├── .env.example          (recommended: versioned template without secrets, see section 18)
├── compose.yaml
│
├── azurite/
│   └── compose.yaml
│
├── caddy/
│   ├── Caddyfile
│   └── compose.yaml
│
├── cms/
│   └── compose.yaml
│
├── frontend/
│   └── compose.yaml
│
└── watchtower/
    └── compose.yaml
```

Each component maintains its own Docker Compose configuration.

The root `compose.yaml` (project name `kiel-sealevel`) documents the shared infrastructure resources:

- Docker networks
- Persistent volumes (declared as external)
- Environment separation

It defines no services. The networks and volumes it describes are created manually (see section 4) and are declared as `external: true` in every component file.

The component compose files do not set a project name, so Compose derives it from their directory (`azurite`, `cms`, `frontend`, ...). This is fine because all networks and volumes are external and referenced by their full names.

---

# 3. Docker Networking

Each environment has isolated Docker networks.

| Network | Purpose |
|----------|---------|
| `kiel-sealevel_staging_proxy` | Caddy and staging applications (frontend, CMS) |
| `kiel-sealevel_preprod_proxy` | Caddy and pre-production applications (frontend, CMS) |
| `kiel-sealevel_staging_internal` | Private staging communication (CMS, PostgreSQL, Azurite). `internal: true` |
| `kiel-sealevel_preprod_internal` | Private pre-production communication (CMS, PostgreSQL, Azurite). `internal: true` |
| `kiel-sealevel_staging_media_proxy` | Caddy and staging Azurite (public read-only media) |
| `kiel-sealevel_preprod_media_proxy` | Caddy and pre-production Azurite (public read-only media) |

Attachments per container (verified on the VM):

| Container | Networks |
|---|---|
| `caddy-rp` | `*_proxy`, `*_media_proxy` (both environments) |
| `frontend-<env>` | `<env>_proxy` |
| `cms-<env>` | `<env>_proxy`, `<env>_internal` |
| `postgres-<env>` | `<env>_internal` |
| `azurite-<env>` | `<env>_internal`, `<env>_media_proxy` |
| `watchtower-<env>` | `kiel-sealevel_default` (talks to the Docker socket only) |

Notes:

- The `*_internal` networks are created with `internal: true`. Containers attached **only** to these networks have no outbound internet access (PostgreSQL is in this situation). Azurite is also on `*_media_proxy`, so it does have outbound access.
- Caddy is never attached to the `*_internal` networks.
- Only containers that need external traffic are attached to the proxy networks.
- Azurite is attached to both `*_internal` (so the CMS can write to it) and `*_media_proxy` (so Caddy can serve media from it).
- Leftover `myapp_*` networks may exist on the VM from an earlier setup. They are not used by this project, except for the `myapp_caddy_*` volumes (see section 13).

---

# 4. Deployment Model

All deployment commands must be executed from the repository root:

```bash
cd ~/kiel-sealevel-infra
```

The root directory contains the shared:

```text
.env
```

file that provides environment variables used by the component Compose configurations.

It is not versioned through Git. It exists on the VM in the root of the repository.

The component compose files are not intended to be executed independently from their own directories.

By default Compose reads `.env` from the directory of the compose file, not from the current directory. To make sure the shared root `.env` is always used, pass it explicitly with `--env-file .env` on every command, as shown below.

- It is **not versioned** and exists only on the VM. It contains secrets.
- It must be readable only by the deploy user: `chmod 600 .env`.
- It is used with `--env-file .env` on every Compose command (see section 4).
- A copy of the filled file must be kept in a secure secret store (password manager, Azure Key Vault). If the VM is lost, this file is lost with it.
- Recommended: commit the template below, with placeholders only, as `.env.example`. Never commit the filled file.

Rules for values:

- Compose interpolates `${VAR}` references inside `.env`, so `${AZURITE_STAGING_KEY}` below resolves to the value defined earlier in the same file. Keep the variables in the order shown.
- A literal `$` in a value must be written as `$$`. The generation commands below produce base64 text, which contains no `$`.
- Do not put spaces around `=`, and do not quote values.
- Staging and pre-production must use **different** secrets.

## Template

Replace every `<NEEDS_TO_BE_FILLED>` before starting the stack.

```env
### GENERAL
ACME_EMAIL=<NEEDS_TO_BE_FILLED>

### AZURE CONTAINER REGISTRY

ACR_REGISTRY=acrkielweupoc.azurecr.io

FRONTEND_IMAGE=kiel-sealevel-frontend
CMS_IMAGE=kiel-sealevel-cms

### WATCHTOWER

DOCKER_CONFIG_FILE=/home/kielboss/.docker-watchtower/config.json

### IMAGE TAGS

STAGING_FE_TAG=staging
STAGING_CMS_TAG=staging

PREPROD_FE_TAG=preprod
PREPROD_CMS_TAG=preprod

### COMMON STRAPI CONFIGURATION

NODE_ENV=production
HOST=0.0.0.0
PORT=1337

DATABASE_CLIENT=postgres
DATABASE_PORT=5432
DATABASE_SSL=false

IS_PROXIED=true

### STAGING - POSTGRESQL

STAGING_DB_NAME=cms_staging
STAGING_DB_USER=cms_staging
STAGING_DB_PASSWORD=<NEEDS_TO_BE_FILLED>

### PRE-PROD - POSTGRESQL

PREPROD_DB_NAME=cms_preprod
PREPROD_DB_USER=cms_preprod
PREPROD_DB_PASSWORD=<NEEDS_TO_BE_FILLED>

### STAGING - AZURITE
AZURITE_STAGING_ACCOUNT=kielstaging
AZURITE_STAGING_KEY=<NEEDS_TO_BE_FILLED>

### PRE-PROD - AZURITE
AZURITE_PREPROD_ACCOUNT=kielpreprod
AZURITE_PREPROD_KEY=<NEEDS_TO_BE_FILLED>

### STAGING - STRAPI SECRETS

STAGING_APP_KEYS=<NEEDS_TO_BE_FILLED>,<NEEDS_TO_BE_FILLED>
STAGING_API_TOKEN_SALT=<NEEDS_TO_BE_FILLED>
STAGING_ADMIN_JWT_SECRET=<NEEDS_TO_BE_FILLED>
STAGING_TRANSFER_TOKEN_SALT=<NEEDS_TO_BE_FILLED>
STAGING_JWT_SECRET=<NEEDS_TO_BE_FILLED>
STAGING_ENCRYPTION_KEY=<NEEDS_TO_BE_FILLED>

STAGING_PUBLIC_URL=https://kiel-sealevel.westeurope.cloudapp.azure.com:8443/cms

STAGING_UPLOAD_PROVIDER=strapi-provider-upload-azure-storage
STAGING_UPLOAD_AZURE_ACCOUNT=kielstaging
STAGING_UPLOAD_AZURE_ACCOUNT_KEY=${AZURITE_STAGING_KEY}
STAGING_UPLOAD_AZURE_CONTAINER=kiel-cms
STAGING_UPLOAD_AZURE_ENDPOINT=http://azurite-staging:10000/kielstaging
STAGING_UPLOAD_AZURE_PUBLIC_URL=https://kiel-sealevel.westeurope.cloudapp.azure.com:8443/media/${STAGING_UPLOAD_AZURE_ACCOUNT}
STAGING_UPLOAD_AZURE_PATH=uploads

### PRE-PROD - STRAPI SECRETS

PREPROD_APP_KEYS=<NEEDS_TO_BE_FILLED>,<NEEDS_TO_BE_FILLED>
PREPROD_API_TOKEN_SALT=<NEEDS_TO_BE_FILLED>
PREPROD_ADMIN_JWT_SECRET=<NEEDS_TO_BE_FILLED>
PREPROD_TRANSFER_TOKEN_SALT=<NEEDS_TO_BE_FILLED>
PREPROD_JWT_SECRET=<NEEDS_TO_BE_FILLED>
PREPROD_ENCRYPTION_KEY=<NEEDS_TO_BE_FILLED>

PREPROD_PUBLIC_URL=https://kiel-sealevel.westeurope.cloudapp.azure.com/cms

PREPROD_UPLOAD_PROVIDER=strapi-provider-upload-azure-storage
PREPROD_UPLOAD_AZURE_ACCOUNT=kielpreprod
PREPROD_UPLOAD_AZURE_ACCOUNT_KEY=${AZURITE_PREPROD_KEY}
PREPROD_UPLOAD_AZURE_CONTAINER=kiel-cms
PREPROD_UPLOAD_AZURE_ENDPOINT=http://azurite-preprod:10000/kielpreprod
PREPROD_UPLOAD_AZURE_PUBLIC_URL=https://kiel-sealevel.westeurope.cloudapp.azure.com/media/${PREPROD_UPLOAD_AZURE_ACCOUNT}
PREPROD_UPLOAD_AZURE_PATH=uploads
```

## Variable reference

| Variable(s) | Used by | Notes |
|---|---|---|
| `ACME_EMAIL` | Caddy | Contact address for Let's Encrypt certificates |
| `ACR_REGISTRY`, `FRONTEND_IMAGE`, `CMS_IMAGE` | CMS and frontend compose files | Image reference is `${ACR_REGISTRY}/<image>:<tag>` |
| `DOCKER_CONFIG_FILE` | Watchtower | Host path of the registry credentials file (section 19) |
| `*_FE_TAG`, `*_CMS_TAG` | Frontend and CMS | Tag each environment runs. Change a `PREPROD_*` tag to pin a release (section 11) |
| `NODE_ENV`, `HOST`, `PORT` | Strapi | Shared by both environments. Port `1337` is also hard-coded in the healthcheck and the Caddyfile |
| `DATABASE_CLIENT`, `DATABASE_PORT`, `DATABASE_SSL` | Strapi | PostgreSQL on the internal network, no TLS |
| `IS_PROXIED` | Strapi | `true`, because Caddy terminates TLS |
| `*_DB_NAME`, `*_DB_USER`, `*_DB_PASSWORD` | PostgreSQL and Strapi | See the note on database passwords below |
| `AZURITE_*_ACCOUNT`, `AZURITE_*_KEY` | Azurite | Storage account name and key. The key must be base64 |
| `*_APP_KEYS`, `*_API_TOKEN_SALT`, `*_ADMIN_JWT_SECRET`, `*_TRANSFER_TOKEN_SALT`, `*_JWT_SECRET`, `*_ENCRYPTION_KEY` | Strapi | Strapi secrets. `*_APP_KEYS` is a comma-separated list without spaces |
| `*_PUBLIC_URL` | Strapi | Public URL including `/cms`. Baked into the admin build too (section 7) |
| `*_UPLOAD_*` | Strapi | Azure upload provider (section 7). The public URL must end with `/media/<account>` |

## Generating secrets

Only for a brand-new environment. For an existing environment, reuse the stored values (see the warning below).

```bash
# Strapi salts, JWT secrets and encryption key (one value each)
openssl rand -base64 32

# Strapi APP_KEYS (two keys, comma-separated, no space)
echo "$(openssl rand -base64 16),$(openssl rand -base64 16)"

# Azurite account key (must be base64)
openssl rand -base64 32

# PostgreSQL password
openssl rand -base64 24
```

Generate a separate value for every variable and for each environment.

## Warnings

- **Do not regenerate secrets on an existing environment.** Changing the Strapi `*_APP_KEYS`, `*_JWT_SECRET`, `*_ADMIN_JWT_SECRET` or `*_API_TOKEN_SALT` invalidates sessions and API tokens. Changing `*_TRANSFER_TOKEN_SALT` invalidates transfer tokens. Changing `*_ENCRYPTION_KEY` makes data that Strapi encrypted with the old key unreadable.
- **Database passwords are applied only when the PostgreSQL volume is first initialised.** Changing `*_DB_PASSWORD` in `.env` later does not change the password inside an existing database, and the CMS then fails to connect. Change the password inside PostgreSQL first (`ALTER USER ... PASSWORD ...`), then update `.env`.
- **Changing an Azurite key** requires recreating both Azurite and the CMS container of that environment (see "Recreate Azurite" in section 7).
- **Changing any variable** only takes effect when the affected containers are recreated with `docker compose ... up -d`. Watchtower does not apply `.env` changes (section 9).

---

## Create Shared Infrastructure Resources

The networks and volumes are created manually, once. Compose does not create them, because they are declared as `external: true`.

Create the networks:

```bash
docker network create kiel-sealevel_staging_proxy
docker network create kiel-sealevel_preprod_proxy
docker network create kiel-sealevel_staging_media_proxy
docker network create kiel-sealevel_preprod_media_proxy
docker network create --internal kiel-sealevel_staging_internal
docker network create --internal kiel-sealevel_preprod_internal
```

Create the volumes:

```bash
docker volume create kiel-sealevel_staging_postgres_data
docker volume create kiel-sealevel_preprod_postgres_data
docker volume create kiel-sealevel_staging_cms_uploads
docker volume create kiel-sealevel_preprod_cms_uploads
docker volume create kiel-sealevel_staging_azurite_data
docker volume create kiel-sealevel_preprod_azurite_data
docker volume create myapp_caddy_data
docker volume create myapp_caddy_config
```

On the existing VM all of these already exist. Run these commands only when rebuilding the host from scratch (see section 20).

---

## Start Services

Recommended order: Azurite, CMS, Frontend, Caddy, Watchtower.

Start Azurite:

```bash
docker compose --env-file .env -f azurite/compose.yaml up -d
```

Start CMS (includes the PostgreSQL containers):

```bash
docker compose --env-file .env -f cms/compose.yaml up -d
```

Start Frontend:

```bash
docker compose --env-file .env -f frontend/compose.yaml up -d
```

Start Caddy:

```bash
docker compose --env-file .env -f caddy/compose.yaml up -d
```

Start Watchtower:

```bash
docker compose --env-file .env -f watchtower/compose.yaml up -d
```

These commands must be executed from the repository root so the shared `.env` file is found.

The VM user must be logged in to the container registry (`docker login`) before the CMS and frontend images can be pulled for the first time. Watchtower uses its own separate credentials file (see section 19).

---

# 5. Public Architecture

The Azure VM hostname is:

```text
https://kiel-sealevel.westeurope.cloudapp.azure.com
```

Both frontend and CMS share the same hostname.
Caddy acts as the single public entrypoint.

Only ports `80`, `443` (pre-production) and `8443` (staging) are published on the host, all by Caddy. The Azure network security group must allow inbound `80`, `443` and `8443`.

---

## Public URLs

### Pre-production

```text
https://kiel-sealevel.westeurope.cloudapp.azure.com
```

### Staging

```text
https://kiel-sealevel.westeurope.cloudapp.azure.com:8443
```

---

## Routing Architecture

### Pre-production

```text
https://kiel-sealevel.westeurope.cloudapp.azure.com/
    -> Frontend

https://kiel-sealevel.westeurope.cloudapp.azure.com/cms/admin
    -> Strapi Administration

https://kiel-sealevel.westeurope.cloudapp.azure.com/cms/api/*
    -> Strapi APIs

https://kiel-sealevel.westeurope.cloudapp.azure.com/media/kielpreprod/kiel-cms/uploads/<file>
    -> Media assets, new uploads (Azurite, read-only)

https://kiel-sealevel.westeurope.cloudapp.azure.com/cms/uploads/<file>
    -> Media assets, legacy uploads (served by Strapi from a volume)
```

### Staging

```text
https://kiel-sealevel.westeurope.cloudapp.azure.com:8443/
    -> Frontend

https://kiel-sealevel.westeurope.cloudapp.azure.com:8443/cms/admin
    -> Strapi Administration

https://kiel-sealevel.westeurope.cloudapp.azure.com:8443/cms/api/*
    -> Strapi APIs

https://kiel-sealevel.westeurope.cloudapp.azure.com:8443/media/kielstaging/kiel-cms/uploads/<file>
    -> Media assets, new uploads (Azurite, read-only)

https://kiel-sealevel.westeurope.cloudapp.azure.com:8443/cms/uploads/<file>
    -> Media assets, legacy uploads (served by Strapi from a volume)
```

---

## Architecture Diagram

```text
Internet
    |
    v
  Caddy
    |
    +---------------------+---------------------------+
    |                     |                           |
    v                     v                           v
Frontend              Strapi (/cms/*)          Azurite (/media/*)
    /                     |                    GET/HEAD only
                          |                           ^
                          +--- PostgreSQL             |
                          |                           |
                          +---- writes (signed) ------+
```

The frontend and CMS share a single hostname.

Strapi is deployed entirely behind the `/cms` URL prefix.

New media is served directly from Azurite through Caddy under `/media`. Legacy media is still served by Strapi under `/cms/uploads`.

---

# 6. Caddy Reverse Proxy

Caddy (container name `caddy-rp`) is responsible for:

- HTTPS termination
- Automatic TLS certificate management
- Reverse proxy routing
- Environment separation
- Exposing frontend, CMS and media through a single hostname

Published ports: `80`, `443` (pre-production) and `8443` (staging).

The Caddyfile is mounted read-only from `caddy/Caddyfile`. The ACME contact email is taken from `ACME_EMAIL` in `.env`.

Known issue: Caddy advertises HTTP/3 (`alt-svc: h3=":8443"`), but only TCP ports are published. Clients that try HTTP/3 over UDP fail and fall back to HTTP/2, so nothing breaks. To silence it, either publish the UDP ports or disable HTTP/3 with `servers { protocols h1 h2 }` in the Caddyfile global block.

---

## Routing Rules

Frontend:

```text
/
```

CMS:

```text
/cms/*           (prefix is stripped before proxying to Strapi)
/admin, /admin/* (proxied to Strapi)
/cms             (redirected to /cms/admin with HTTP 308)
```

Media:

```text
/media/*
```

Media rules:

- Only `GET` and `HEAD` are allowed. Any other method returns `405`.
- The `/media` prefix is stripped, then the request is proxied to `azurite-<env>:10000`.
- Azurite runs with `--disableProductStyleUrl`, so it uses path-style URLs:
  `/<account>/<container>/<blob path>`.

The frontend NGINX container serves static frontend assets only.
The frontend does not proxy API requests.
All API and media traffic is routed through Caddy.

---

## TLS Certificates

Certificates are automatically issued and renewed using ACME.
Persistent storage uses:

```text
myapp_caddy_data
myapp_caddy_config
```

These volumes must be retained across updates and redeployments.
Do not remove them unless certificate regeneration is intentionally required.

---

# 7. Strapi Configuration

## Deployment Path

Strapi is deployed under:

```text
/cms
```

Public resources:

```text
/cms/admin
/cms/api/*
/cms/uploads/*    (legacy media only, see "Uploaded Media")
```

---

## Public URL

### Pre-production

```env
PUBLIC_URL=https://kiel-sealevel.westeurope.cloudapp.azure.com/cms
```

### Staging

```env
PUBLIC_URL=https://kiel-sealevel.westeurope.cloudapp.azure.com:8443/cms
```

Changing the public URL requires rebuilding the CMS container image.

---

## Administration Interface

The administration UI is exposed through:

```text
/cms/admin
```

The admin build configuration and runtime configuration must remain consistent with the deployment URL structure.

---

## Containers

`cms/compose.yaml` defines four containers:

| Container | Image | Notes |
|---|---|---|
| `postgres-staging` | `postgres:17` | Internal network only. Volume `staging_postgres_data` |
| `postgres-preprod` | `postgres:17` | Internal network only. Volume `preprod_postgres_data` |
| `cms-staging` | `${ACR_REGISTRY}/${CMS_IMAGE}:${STAGING_CMS_TAG}` | Proxy + internal networks. Volume `staging_cms_uploads`. Watchtower scope `staging` |
| `cms-preprod` | `${ACR_REGISTRY}/${CMS_IMAGE}:${PREPROD_CMS_TAG}` | Proxy + internal networks. Volume `preprod_cms_uploads`. Watchtower scope `preprod` |

Each CMS container waits for its PostgreSQL container to be healthy before starting (`depends_on` with `service_healthy`).

---

## Strapi Configuration Files

These files live in the CMS repository, not in this one. The runtime behaviour documented here depends on them.

`config/plugins.ts`:

- Selects the upload provider from `UPLOAD_PROVIDER` (default `local`). When it equals `strapi-provider-upload-azure-storage`, the Azure provider is configured.
- Provider options: `authType: default`, `publicAccessType: blob`, `createContainerIfNotExist: true`.
- Provider options read from the environment: `UPLOAD_AZURE_ACCOUNT`, `UPLOAD_AZURE_ACCOUNT_KEY`, `UPLOAD_AZURE_ENDPOINT` (`serviceBaseURL`), `UPLOAD_AZURE_CONTAINER`, `UPLOAD_AZURE_PUBLIC_URL` (`cdnBaseURL`), `UPLOAD_AZURE_PATH` (`defaultPath`).
- Upload security: only these types are allowed: `image/*`, `video/*`, `audio/*`, PDF, `model/gltf-binary`, Word, OOXML, `text/plain`, `text/csv`. Executables, shell scripts and `image/svg+xml` are explicitly denied. Uploads of other types are rejected by Strapi.

`config/middlewares.ts`:

- Builds the Content Security Policy at startup from the **origin** of `UPLOAD_AZURE_PUBLIC_URL` (for example `https://kiel-sealevel.westeurope.cloudapp.azure.com:8443`).
- That origin is added to `img-src`, `media-src` and `connect-src`, so the admin panel can display media served from `/media`.
- If `UPLOAD_AZURE_PUBLIC_URL` is not set, the default `strapi::security` is used and media from `/media` would be blocked in the admin panel.

Consequence: changing `UPLOAD_AZURE_PUBLIC_URL` needs the CMS container to be recreated (the CSP is computed at startup), but not an image rebuild.

---

## Uploaded Media

There are two sources of media. Both are in use.

### New uploads (Azurite)

Uploaded files are stored in Azurite by the `strapi-provider-upload-azure-storage` provider and are served publicly through Caddy:

```text
/media/<account>/<container>/<path>/<file>
```

Examples:

```text
/media/kielstaging/kiel-cms/uploads/example-image.webp
/media/kielpreprod/kiel-cms/uploads/document.pdf
```

Strapi stores these full public URLs in its database, built from `UPLOAD_AZURE_PUBLIC_URL`.

### Legacy uploads (Strapi local volume)

Files uploaded before the switch to Azurite are stored on the `*_cms_uploads` volumes, mounted at `/opt/app/public/uploads` in the CMS containers. Their database records have `/uploads/...` URLs, which are served by Strapi through Caddy:

```text
/cms/uploads/<file>
```

These still work (verified: HTTP 200, `X-Powered-By: Strapi`). At the time of writing the volumes hold 28 files (staging) and 91 files (pre-production).

**Do not remove the `*_cms_uploads` volumes or their mounts** from `cms/compose.yaml`. Doing so breaks every legacy media URL.

Migrating legacy files into Azurite would require uploading them to the Azurite container and rewriting the URLs in the database. This has not been done and is not required for things to work.

---

## Integrating Object Storage (Azurite)

Azurite is used as a local Azure Blob Storage emulator for Strapi media uploads.

It provides an Azure Blob Storage-compatible API, allowing Strapi to use the same Azure Storage upload provider configuration in both environments without requiring a real Azure Storage account.

Two independent Azurite instances are deployed (`azurite/compose.yaml`):

| Service | Environment | Storage Account |
|---|---|---|
| `azurite-staging` | Staging | `kielstaging` |
| `azurite-preprod` | Pre-production | `kielpreprod` |

Each instance:

- Runs only the blob service (`azurite-blob`) on port `10000`, with `--disableProductStyleUrl`.
- Has its own persistent Docker volume.
- Has its own storage account and key.
- Is attached to its environment's `*_internal` network (CMS access, signed writes) and `*_media_proxy` network (Caddy access, anonymous reads).

No host port mappings are used.

## Architecture

```text
                 STAGING
              ┌──────────────┐
              │  cms-staging │
              └──────┬───────┘
                     │ staging_internal
                     │ (signed requests, read/write)
              ┌──────▼─────────┐        staging_media_proxy
              │ azurite-staging│◄─────────────────────────── Caddy
              └──────┬─────────┘        (anonymous GET/HEAD via /media)
                     │
              staging_azurite_data


               PRE-PRODUCTION
              ┌──────────────┐
              │  cms-preprod │
              └──────┬───────┘
                     │ preprod_internal
                     │ (signed requests, read/write)
              ┌──────▼─────────┐        preprod_media_proxy
              │ azurite-preprod│◄─────────────────────────── Caddy
              └──────┬─────────┘        (anonymous GET/HEAD via /media)
                     │
              preprod_azurite_data
```

Azurite is not published on any host port. It is reachable from the internet only through the read-only `/media/*` route in Caddy.

## Environment Variables

Azurite credentials and Strapi upload configuration are maintained in the root `.env` file. The complete file is documented in section 18. The upload-related part is:

```env
### STAGING - AZURITE
AZURITE_STAGING_ACCOUNT=kielstaging
AZURITE_STAGING_KEY=<REDACTED>

### PRE-PROD - AZURITE
AZURITE_PREPROD_ACCOUNT=kielpreprod
AZURITE_PREPROD_KEY=<REDACTED>
```

The corresponding Strapi configuration references the same account names and keys:

```env
### STAGING - STRAPI UPLOAD
STAGING_UPLOAD_PROVIDER=strapi-provider-upload-azure-storage
STAGING_UPLOAD_AZURE_ACCOUNT=kielstaging
STAGING_UPLOAD_AZURE_ACCOUNT_KEY=${AZURITE_STAGING_KEY}
STAGING_UPLOAD_AZURE_CONTAINER=kiel-cms
STAGING_UPLOAD_AZURE_ENDPOINT=http://azurite-staging:10000/kielstaging
STAGING_UPLOAD_AZURE_PUBLIC_URL=https://kiel-sealevel.westeurope.cloudapp.azure.com:8443/media/${STAGING_UPLOAD_AZURE_ACCOUNT}
STAGING_UPLOAD_AZURE_PATH=uploads

### PRE-PROD - STRAPI UPLOAD
PREPROD_UPLOAD_PROVIDER=strapi-provider-upload-azure-storage
PREPROD_UPLOAD_AZURE_ACCOUNT=kielpreprod
PREPROD_UPLOAD_AZURE_ACCOUNT_KEY=${AZURITE_PREPROD_KEY}
PREPROD_UPLOAD_AZURE_CONTAINER=kiel-cms
PREPROD_UPLOAD_AZURE_ENDPOINT=http://azurite-preprod:10000/kielpreprod
PREPROD_UPLOAD_AZURE_PUBLIC_URL=https://kiel-sealevel.westeurope.cloudapp.azure.com/media/${PREPROD_UPLOAD_AZURE_ACCOUNT}
PREPROD_UPLOAD_AZURE_PATH=uploads
```

Two different URLs are involved, and they must not be mixed up:

| Variable | Used by | Value |
|---|---|---|
| `UPLOAD_AZURE_ENDPOINT` | Strapi, server-side | Internal Azurite URL, including the account name |
| `UPLOAD_AZURE_PUBLIC_URL` | Browsers | Public Caddy URL: `https://<host>[:8443]/media/<account>` |

`UPLOAD_AZURE_PUBLIC_URL` must **not** point at `azurite-*:10000` or `127.0.0.1`. It must include the account name as its last path segment, because Azurite uses path-style URLs. The container name and `uploads` path are appended by the provider.

Changes to `.env` take effect only when the containers are recreated (see section 9 for why Watchtower does not do this).

## Strapi Integration

The CMS Docker Compose configuration passes the environment-specific upload variables to each Strapi instance.

Staging:

```yaml
UPLOAD_PROVIDER: ${STAGING_UPLOAD_PROVIDER}
UPLOAD_AZURE_ACCOUNT: ${STAGING_UPLOAD_AZURE_ACCOUNT}
UPLOAD_AZURE_ACCOUNT_KEY: ${STAGING_UPLOAD_AZURE_ACCOUNT_KEY}
UPLOAD_AZURE_CONTAINER: ${STAGING_UPLOAD_AZURE_CONTAINER}
UPLOAD_AZURE_ENDPOINT: ${STAGING_UPLOAD_AZURE_ENDPOINT}
UPLOAD_AZURE_PUBLIC_URL: ${STAGING_UPLOAD_AZURE_PUBLIC_URL}
UPLOAD_AZURE_PATH: ${STAGING_UPLOAD_AZURE_PATH}
```

Pre-production:

```yaml
UPLOAD_PROVIDER: ${PREPROD_UPLOAD_PROVIDER}
UPLOAD_AZURE_ACCOUNT: ${PREPROD_UPLOAD_AZURE_ACCOUNT}
UPLOAD_AZURE_ACCOUNT_KEY: ${PREPROD_UPLOAD_AZURE_ACCOUNT_KEY}
UPLOAD_AZURE_CONTAINER: ${PREPROD_UPLOAD_AZURE_CONTAINER}
UPLOAD_AZURE_ENDPOINT: ${PREPROD_UPLOAD_AZURE_ENDPOINT}
UPLOAD_AZURE_PUBLIC_URL: ${PREPROD_UPLOAD_AZURE_PUBLIC_URL}
UPLOAD_AZURE_PATH: ${PREPROD_UPLOAD_AZURE_PATH}
```

The Strapi upload provider is:

`strapi-provider-upload-azure-storage`

Its configuration (see "Strapi Configuration Files") uses:

- Authentication type: `default`
- Public access type: `blob`
- Automatic container creation: enabled
- Default upload path: `uploads`

Strapi runs a "create container if not exists" request before each operation. The resulting `PUT ...?restype=container` -> `409` lines in the Azurite logs are expected and harmless.

### Container access level (important)

The provider applies the public access level (`blob`) **only when it creates the container**. If the container `kiel-cms` already existed in a private state, it stays private: uploads (signed) work, but anonymous reads through `/media/*` fail with `403` or `404`.

This happened on both environments and has been fixed on both (staging and pre-production). The setting is stored in the Azurite volume, so it persists. It only needs to be repeated if the container is created some other way than by the Strapi provider.

See "Fix: Azurite container is private" in the Troubleshooting section.

## Deployment

All commands must be executed from the infrastructure repository root.

### Validate Configuration

```bash
docker compose \
  --env-file .env \
  -f azurite/compose.yaml \
  config
```

### Start Azurite

```bash
docker compose \
  --env-file .env \
  -f azurite/compose.yaml \
  up -d
```

### Check Running Containers

```bash
docker ps --filter name=azurite
```

### Check Logs

Pre-production:

```bash
docker logs azurite-preprod
```

Staging:

```bash
docker logs azurite-staging
```

Expected startup message:

```text
Azurite Blob service is starting on 0.0.0.0:10000
Azurite Blob service successfully listens on http://0.0.0.0:10000
```

### Restart Azurite

```bash
docker compose \
  --env-file .env \
  -f azurite/compose.yaml \
  restart
```

### Recreate Azurite

Use this when changing credentials or container configuration:

```bash
docker compose \
  --env-file .env \
  -f azurite/compose.yaml \
  up -d --force-recreate
```

When changing the CMS upload environment variables, recreate the corresponding CMS containers as well.

## Deployment Verification

### Verify Network Connectivity

Test connectivity from the CMS containers.

Pre-production:

```bash
docker exec cms-preprod node -e \
  "fetch('http://azurite-preprod:10000').then(r => console.log(r.status)).catch(console.error)"
```

Staging:

```bash
docker exec cms-staging node -e \
  "fetch('http://azurite-staging:10000').then(r => console.log(r.status)).catch(console.error)"
```

An HTTP 400 response is expected when requesting the Blob service root without a valid Azure Storage API request. It confirms that the service is reachable.

Test connectivity from Caddy (anonymous request to a real blob; expect `200`):

```bash
docker exec caddy-rp wget -S -O /dev/null \
  http://azurite-staging:10000/kielstaging/kiel-cms/uploads/<file>
```

A `403` with "Server failed to authenticate the request" means the container is private (see Troubleshooting).

### Verify CMS Environment Variables

```bash
docker exec cms-staging printenv | grep '^UPLOAD_'
```

```bash
docker exec cms-preprod printenv | grep '^UPLOAD_'
```

Verify that the account, endpoint, container, public URL and provider settings match the intended environment.

### Verify Upload Provider Installation

```bash
docker exec cms-staging node -e \
  "console.log(require.resolve('strapi-provider-upload-azure-storage'))"
```

The provider and its Azure SDK dependencies are installed as part of the CMS image. The Azure SDK is not resolvable directly with `node -e` from the app root, because it lives in the provider's own dependency tree.

## Persistent Storage (Azurite)

Azurite uses separate Docker volumes:

| Volume | Purpose |
|---|---|
| `kiel-sealevel_staging_azurite_data` | Staging Blob Storage data |
| `kiel-sealevel_preprod_azurite_data` | Pre-production Blob Storage data |

These volumes are external Docker volumes and must exist before starting the services.

They preserve uploaded files across container recreation and restarts.

**Important:** Do not remove these volumes during routine deployments. Removing them permanently deletes the corresponding environment's stored media. There are currently no backups (see "Backups" in section 13).

## Important Considerations

- Staging and pre-production use independent Azurite instances.
- Each instance uses its own storage account credentials.
- Azurite is not published on any host port.
- Anonymous access is read-only and only through Caddy's `/media/*` route (`GET` and `HEAD` only).
- Writes require the account key and are only possible from the CMS over the internal network.
- The internal endpoint (`UPLOAD_AZURE_ENDPOINT`) is used by Strapi, never by browsers.
- Public media URLs (`UPLOAD_AZURE_PUBLIC_URL`) must be configured separately and must include the account name.
- Azurite is the only copy of the new media and is not backed up yet. See "Backups" in section 13.
- Azurite responses carry no CORS headers. If the frontend loads media in a way that requires CORS (for example `fetch`, canvas or WebGL textures) and the browser reports CORS errors, add the required `Access-Control-Allow-Origin` header in the `/media` handler in the Caddyfile.

---

# 8. Frontend Integration

## Containers

`frontend/compose.yaml` defines two containers:

| Container | Image | Notes |
|---|---|---|
| `frontend-staging` | `${ACR_REGISTRY}/${FRONTEND_IMAGE}:${STAGING_FE_TAG}` | `staging_proxy` network. Watchtower scope `staging` |
| `frontend-preprod` | `${ACR_REGISTRY}/${FRONTEND_IMAGE}:${PREPROD_FE_TAG}` | `preprod_proxy` network. Watchtower scope `preprod` |

The frontend containers are attached only to their proxy network. They have no volumes and no published ports. NGINX listens on port `8080` inside the container, and Caddy proxies to `frontend-<env>:8080`.

## Behaviour

The frontend is a static SPA served by NGINX.

NGINX serves only:

```text
/
/assets/*
```

The frontend should access CMS resources through:

```text
/cms/api/*
```

Media URLs are returned by the Strapi API exactly as stored in the database. They can be of two kinds:

```text
https://<host>[:8443]/media/<account>/kiel-cms/uploads/<file>    (new uploads)
/cms/uploads/<file>   or   https://<host>[:8443]/cms/uploads/<file>   (legacy uploads)
```

The frontend should use media URLs as returned and should not rewrite them. If a legacy URL is relative (starts with `/uploads/` without `/cms`), it must be resolved against the CMS base URL.

---

## Correct API Usage

Correct:

```text
/cms/api/public/scenes
```

Incorrect:

```text
/api/public/scenes
```

---

# 9. Watchtower

Watchtower monitors container images and automatically recreates containers when a new image is published under the same tag.

Two independent instances run, one per environment (`watchtower/compose.yaml`):

| Container | Scope | Watches |
|---|---|---|
| `watchtower-staging` | `staging` | `frontend-staging`, `cms-staging` |
| `watchtower-preprod` | `preprod` | `frontend-preprod`, `cms-preprod` |

Image: `nickfedor/watchtower:1.24.1` (pinned version).

Settings used by both instances:

| Option | Meaning |
|---|---|
| `--scope <env>` | Only manage containers with the matching `com.centurylinklabs.watchtower.scope` label |
| `--label-enable` | Only manage containers labeled `com.centurylinklabs.watchtower.enable=true` |
| `--interval 60` | Check for new images every 60 seconds |
| `--cleanup` | Remove old images after updating |

Labels on the monitored containers:

```yaml
labels:
  - "com.centurylinklabs.watchtower.enable=true"
  - "com.centurylinklabs.watchtower.scope=staging"
```

Only the frontend and CMS containers are labeled. PostgreSQL, Azurite and Caddy are not updated by Watchtower and must be updated manually.

## Registry credentials

Watchtower authenticates to the container registry (ACR) using a Docker config file, whose path is set in `.env`:

```env
DOCKER_CONFIG_FILE=/home/kielboss/.docker-watchtower/config.json
```

It is mounted read-only into both Watchtower containers as `/config.json`, together with `/var/run/docker.sock`. This file contains registry credentials and must never be committed to Git. If the registry credentials expire or are rotated, update this file and restart both Watchtower containers.

Section 19 explains how to generate this file for ACR and for other registries.

## Important behaviour

Watchtower recreates a container using that container's **existing configuration** (environment variables, networks, volumes) and only swaps the image. It does not re-read `compose.yaml` or `.env`.

Therefore:

- A new image with an unchanged tag is deployed automatically.
- A change in `.env` or in a compose file (for example `UPLOAD_AZURE_PUBLIC_URL`) is **not** applied by Watchtower. Apply it manually:

```bash
docker compose --env-file .env -f cms/compose.yaml up -d
```

Healthy operation looks like this in the logs (one line per minute, `scanned=2`):

```text
level=info msg="Update session completed" failed=0 notify=no scanned=2 skipped=0 updated=0
```

An update looks like this:

```text
msg="Found new image" container=cms-preprod ...
msg="Stopping container" ...
msg="Started new container" ...
msg="Update session completed" failed=0 ... updated=1
```

Watchtower logs:

```bash
docker logs -f watchtower-staging
docker logs -f watchtower-preprod
```

---

# 10. Healthchecks

| Container | Check | Interval | Start period |
|---|---|---|---|
| `postgres-*` | `pg_isready` for the configured user and database | 10s | none |
| `cms-*` | Node `fetch` of `http://127.0.0.1:1337/admin`. Healthy if the status is below 500 | 30s | 60s |
| `frontend-*` | `wget --spider http://127.0.0.1:8080/` | 30s | 10s |
| `azurite-*` | Node TCP connect to `127.0.0.1:10000` | 30s | 10s | # optional
| `caddy-rp` | `wget --spider http://127.0.0.1:2019/config/` (admin API) | 30s | 10s | # optional

Watchtower has a built-in healthcheck from its image. Azurite and Caddy checks can be defined in their compose files (section 20).

View health status:

```bash
docker ps
docker inspect cms-staging --format '{{json .State.Health}}'
```

---

# 11. CI/CD Flow

## Staging

Triggered by push to `main`.

```text
GitHub Push
      |
      v
GitHub Actions
      |
      v
Build Image
      |
      v
Push to ACR
      |
      v
Tag: staging
      |
      v
Watchtower (scope staging, every 60s)
      |
      v
Container Recreated
```

---

## Pre-production

Triggered by GitHub Release.

```text
GitHub Release
      |
      v
GitHub Actions
      |
      v
Build Image
      |
      v
Push to ACR
      |
      +----> preprod
      |
      +----> vX.Y.Z
      |
      v
Watchtower (scope preprod, every 60s)
      |
      v
Container Recreated
```

Each release pushes the same image under two tags: the semantic version (`vX.Y.Z`) and the moving tag `preprod`.

- The running pre-production containers use the `preprod` tag (`PREPROD_FE_TAG` and `PREPROD_CMS_TAG`). Watchtower follows that tag.
- The `vX.Y.Z` tags are immutable references to specific releases.

Rollback of pre-production to an earlier release:

1. In `.env`, set `PREPROD_CMS_TAG` (and/or `PREPROD_FE_TAG`) to the desired `vX.Y.Z`.
2. Recreate the container: `docker compose --env-file .env -f cms/compose.yaml up -d`.
3. Watchtower then watches that fixed tag and will not move the container forward.
4. To return to automatic updates, set the tag back to `preprod` and recreate again.

---

# 12. Strapi Content Security Policy

The admin panel is served with a Content Security Policy built in `config/middlewares.ts` (see section 7). Media from `/media` appears in the admin only if its origin is allowed by that policy. The origin comes from `UPLOAD_AZURE_PUBLIC_URL`.

Verify the policy currently served:

```bash
curl -sI https://kiel-sealevel.westeurope.cloudapp.azure.com:8443/cms/admin | grep -i content-security-policy
```

`img-src` and `media-src` should contain the public origin, for example `https://kiel-sealevel.westeurope.cloudapp.azure.com:8443`.

This policy applies to responses served by Strapi. The frontend's own policy, if any, is configured in NGINX in the frontend repository.

---

# 13. Persistent Storage

Persistent Docker volumes preserve data across container recreation.

Expected volumes:

| Volume | Purpose |
|----------|---------|
| `myapp_caddy_data` | TLS certificates |
| `myapp_caddy_config` | Caddy state |
| `kiel-sealevel_staging_postgres_data` | Staging database |
| `kiel-sealevel_preprod_postgres_data` | Pre-production database |
| `kiel-sealevel_staging_azurite_data` | Staging media, new uploads (Azurite) |
| `kiel-sealevel_preprod_azurite_data` | Pre-production media, new uploads (Azurite) |
| `kiel-sealevel_staging_cms_uploads` | Staging legacy media, still served at `/cms/uploads/*` (28 files) |
| `kiel-sealevel_preprod_cms_uploads` | Pre-production legacy media, still served at `/cms/uploads/*` (91 files) |

Staging and pre-production must never share storage.

## Backups

**Not implemented yet.** The PostgreSQL, Azurite and legacy uploads volumes hold the only copy of the CMS content and media, on a single VM. Deleting a volume, or losing the VM disk, means permanent data loss.

Until a backup procedure exists:

- Never run `docker compose down -v`, `docker volume rm` or `docker volume prune` on this host.
- Take a manual copy before risky changes (for example a `pg_dump` of the database, or a copy of the Azurite volume).

The `.env` file (section 18) is also not versioned and not backed up. Keep a copy in a secure secret store.

---

# 14. Deployment Verification

Verify Frontend:

```bash
curl -I https://kiel-sealevel.westeurope.cloudapp.azure.com
```

Verify CMS Admin:

```bash
curl -I \
https://kiel-sealevel.westeurope.cloudapp.azure.com/cms/admin
```

Expected:

```text
HTTP 200
X-Powered-By: Strapi
```

Verify API:

```bash
curl \
https://kiel-sealevel.westeurope.cloudapp.azure.com/cms/api/public/scenes
```

Expected:

```json
{
  "data": []
}
```

(or application data)

Verify new uploads (pre-production):

```bash
curl -I \
https://kiel-sealevel.westeurope.cloudapp.azure.com/media/kielpreprod/kiel-cms/uploads/<file>
```

Verify new uploads (staging):

```bash
curl -I \
https://kiel-sealevel.westeurope.cloudapp.azure.com:8443/media/kielstaging/kiel-cms/uploads/<file>
```

Expected:

```text
HTTP 200
Content-Type: image/jpeg   (or the file's actual type)
Server: Azurite-Blob/...
Via: 1.1 Caddy
```

Verify legacy uploads (use a real file name from the volume):

```bash
docker run --rm -v kiel-sealevel_staging_cms_uploads:/v alpine ls /v | head -3

curl -I \
https://kiel-sealevel.westeurope.cloudapp.azure.com:8443/cms/uploads/<file>
```

Expected:

```text
HTTP 200
X-Powered-By: Strapi
```

Verify that writes to `/media` are rejected:

```bash
curl -i -X PUT \
https://kiel-sealevel.westeurope.cloudapp.azure.com:8443/media/kielstaging/kiel-cms/uploads/test.txt
```

Expected:

```text
HTTP 405
```

---

# 15. Operations

Pull latest images:

```bash
docker compose --env-file .env -f frontend/compose.yaml pull
docker compose --env-file .env -f cms/compose.yaml pull
```

Restart Frontend:

```bash
docker compose --env-file .env -f frontend/compose.yaml down
docker compose --env-file .env -f frontend/compose.yaml up -d
```

Restart CMS:

```bash
docker compose --env-file .env -f cms/compose.yaml down
docker compose --env-file .env -f cms/compose.yaml up -d
```

Never add `-v` to `down`: it would delete volumes.

Apply an `.env` or compose change to the CMS (Watchtower does not do this):

```bash
docker compose --env-file .env -f cms/compose.yaml up -d
```

Check the Caddyfile correctness then reload the configuration:

```bash
docker exec caddy-rp \
  caddy validate \
  --config /etc/caddy/Caddyfile

docker exec caddy-rp \
  caddy reload \
  --config /etc/caddy/Caddyfile
```

---

# 16. Useful Commands

Running containers:

```bash
docker ps
```

All containers:

```bash
docker ps -a
```

Docker networks:

```bash
docker network ls
```

Docker volumes:

```bash
docker volume ls
```

Follow CMS logs:

```bash
docker logs -f cms-preprod
```

Follow Frontend logs:

```bash
docker logs -f frontend-preprod
```

Follow Caddy logs:

```bash
docker logs -f caddy-rp
```

Follow Azurite logs:

```bash
docker logs -f azurite-staging
```

Follow Watchtower logs:

```bash
docker logs -f watchtower-staging
```

Check networks a container is attached to:

```bash
docker inspect caddy-rp --format '{{json .NetworkSettings.Networks}}' | jq 'keys'
```

Check which ports are listening on the host (only 80, 443 and 8443 are expected):

```bash
sudo ss -tlnp | grep -E ':(80|443|8443|10000|5432|1337)\b'
```

Check Docker service:

```bash
sudo systemctl status docker
```

Start Docker:

```bash
sudo systemctl start docker
```

---

# 17. Troubleshooting

## Verify Caddy Can Reach Strapi

Enter the Caddy container:

```bash
docker exec -it caddy-rp sh
```

Test connectivity:

```bash
wget -qO- http://cms-preprod:1337/admin
```

Expected:

```text
HTML response from Strapi
```

---

## Verify Caddy Can Reach Azurite

```bash
docker exec caddy-rp wget -S -O /dev/null \
  http://azurite-staging:10000/kielstaging/kiel-cms/uploads/<file>
```

Expected: `HTTP/1.1 200 OK`.

If the name `azurite-staging` does not resolve, Caddy is not attached to `kiel-sealevel_staging_media_proxy`.

---

## Verify Network Attachments

Inspect network:

```bash
docker network inspect kiel-sealevel_preprod_proxy
```

Confirm:

```text
caddy-rp
cms-preprod
frontend-preprod
```

are attached.

For media, inspect:

```bash
docker network inspect kiel-sealevel_preprod_media_proxy
```

Confirm:

```text
caddy-rp
azurite-preprod
```

are attached.

---

## Verify Strapi Is Listening

```bash
docker exec cms-preprod \
  sh -c "netstat -tlnp 2>/dev/null || ss -tlnp"
```

Expected:

```text
0.0.0.0:1337 LISTEN
```

---

## Verify Runtime Configuration

```bash
docker exec cms-preprod env | sort
```

Verify:

```text
HOST=0.0.0.0
PORT=1337
PUBLIC_URL=https://kiel-sealevel.westeurope.cloudapp.azure.com/cms
UPLOAD_AZURE_PUBLIC_URL=https://kiel-sealevel.westeurope.cloudapp.azure.com/media/kielpreprod
```

---

## Verify Running Image

CMS:

```bash
docker inspect cms-preprod \
  --format='{{.Config.Image}}'
```

Frontend:

```bash
docker inspect frontend-preprod \
  --format='{{.Config.Image}}'
```

Useful when validating deployments after image updates.

---

## Fix: Azurite container is private

Symptom: uploads work from the CMS, but `/media/...` returns `403` or `404`, and Azurite logs show no matching anonymous `GET`. A direct request from Caddy returns:

```text
HTTP/1.1 403 Server failed to authenticate the request.
```

Cause: the container `kiel-cms` has no public access level. The Strapi provider only sets `blob` access when it creates the container.

Fix: set the access level to `blob`. The command below uses a temporary Node container on the `media_proxy` network. This network has internet access (needed for `npm`) and reaches Azurite. Do **not** use the `*_internal` networks for this: they have no internet access and `npm install` will fail.

Staging:

```bash
docker run --rm --network kiel-sealevel_staging_media_proxy \
  -e KEY="$(grep ^AZURITE_STAGING_KEY .env | cut -d= -f2-)" \
  node:22-alpine sh -c '
    mkdir /w && cd /w && npm init -y >/dev/null && npm i @azure/storage-blob
    node -e "
      const {BlobServiceClient,StorageSharedKeyCredential}=require(\"@azure/storage-blob\");
      const cred=new StorageSharedKeyCredential(\"kielstaging\",process.env.KEY);
      const c=new BlobServiceClient(\"http://azurite-staging:10000/kielstaging\",cred).getContainerClient(\"kiel-cms\");
      c.getAccessPolicy().then(r=>{console.log(\"before:\",r.blobPublicAccess);return c.setAccessPolicy(\"blob\")}).then(()=>console.log(\"set to blob\"));
    "
  '
```

Pre-production:

```bash
docker run --rm --network kiel-sealevel_preprod_media_proxy \
  -e KEY="$(grep ^AZURITE_PREPROD_KEY .env | cut -d= -f2-)" \
  node:22-alpine sh -c '
    mkdir /w && cd /w && npm init -y >/dev/null && npm i @azure/storage-blob
    node -e "
      const {BlobServiceClient,StorageSharedKeyCredential}=require(\"@azure/storage-blob\");
      const cred=new StorageSharedKeyCredential(\"kielpreprod\",process.env.KEY);
      const c=new BlobServiceClient(\"http://azurite-preprod:10000/kielpreprod\",cred).getContainerClient(\"kiel-cms\");
      c.getAccessPolicy().then(r=>{console.log(\"before:\",r.blobPublicAccess);return c.setAccessPolicy(\"blob\")}).then(()=>console.log(\"set to blob\"));
    "
  '
```

Expected output:

```text
before: undefined
set to blob
```

`before: undefined` means the container was private. The setting is stored with the container in the Azurite volume, so it persists across restarts and recreation.

---

## Watchtower Does Not Update a Container

Check the logs:

```bash
docker logs --tail 50 watchtower-staging
```

Common causes:

- The container is missing the `enable=true` label or has a different scope label.
- Registry credentials in the Docker config file (`DOCKER_CONFIG_FILE`) are expired or invalid. Regenerate the file (section 19) and restart the Watchtower containers.
- The new image was pushed under a different tag from the one the container uses (for example the container is pinned to a `vX.Y.Z` tag after a rollback).
- The change is in `.env` or a compose file rather than in the image. Watchtower never applies those. Run `docker compose ... up -d` manually.

---

## Common Symptoms

| Symptom | Likely Cause |
|----------|-------------|
| HTTP 502 from Caddy | CMS, frontend or Azurite container unavailable, or Caddy not attached to the right network |
| Frontend HTML returned from API endpoint | Request routed to frontend instead of Strapi |
| Admin loads but API returns 404 | Incorrect API route or frontend configuration |
| `/media/*` returns 403 or 404, uploads work | Azurite container is private. See "Fix: Azurite container is private" |
| `/media/*` returns 404 only for some files | Wrong path (missing account or container segment), or the file is a legacy upload that lives under `/cms/uploads/` instead |
| `/media/*` returns 405 | Request method is not `GET` or `HEAD` (expected for writes) |
| `/cms/uploads/*` returns 404 | File is not on the `*_cms_uploads` volume, or the volume is no longer mounted in the CMS container |
| Image URLs in the CMS point to `azurite-*:10000`, `127.0.0.1` or lack the account segment | `UPLOAD_AZURE_PUBLIC_URL` is wrong. Fix `.env` and recreate the CMS container. Existing records keep old URLs |
| Images upload fine but do not display in the admin panel | `UPLOAD_AZURE_PUBLIC_URL` origin missing from the CSP. Check section 12 and recreate the CMS container |
| Upload rejected by Strapi | File type is not in `allowedTypes` in `config/plugins.ts`, or is denied (for example SVG) |
| Browser reports CORS errors on media | Add CORS headers in the `/media` handler of the Caddyfile |
| `PUT ...?restype=container` 409 in Azurite logs | Expected: Strapi checks whether the container exists. Harmless |
| Admin assets fail to load | Incorrect `PUBLIC_URL` or admin base URL |
| TLS certificate problems | Missing or deleted Caddy volumes |
| Old application version visible | Updated image not pulled, Watchtower not updating (see above), or container not recreated |
| Compose variables are empty or warnings about unset variables | `.env` not found. Run from the repository root and pass `--env-file .env` |
| `npm install` fails inside a helper container | Container is on an `internal: true` network. Use a `*_media_proxy` network |
| `unauthorized` or `denied` when pulling images | Registry credentials missing or expired (host login for manual pulls, section 19 for Watchtower) |

Always verify routing, image versions, and network attachments before modifying volume or TLS configuration.

---

# 18. Watchtower Registry Credentials

Watchtower needs read access to the container registry to detect and pull new images. It reads a Docker `config.json` file, mounted into the container as `/config.json` from the path in `DOCKER_CONFIG_FILE`.

This file is separate from the VM user's own Docker login (`~/.docker/config.json`). Use a dedicated, pull-only identity for Watchtower, never a personal account or an admin credential.

## Format

The file contains one entry per registry. `auth` is the base64 encoding of `username:password`:

```json
{
  "auths": {
    "acrkielweupoc.azurecr.io": {
      "auth": "<base64 of username:password>"
    }
  }
}
```

## Option A: ACR repository-scoped token (recommended)

A token can be limited to read-only access on specific repositories. Requires the Azure CLI and permission to manage the registry.

1. Create a scope map that allows pulling only the two repositories this stack uses:

```bash
az acr scope-map create \
  --name watchtower-pull-map \
  --registry acrkielweupoc \
  --repository kiel-sealevel-cms content/read \
  --repository kiel-sealevel-frontend content/read
```

2. Create a token bound to that scope map. The output contains the generated passwords. They are shown only once, so copy `password1` immediately:

```bash
az acr token create \
  --name watchtower-pull \
  --registry acrkielweupoc \
  --scope-map watchtower-pull-map
```

To allow pulling every repository in the registry instead, use the built-in scope map `_repositories_pull` in place of `watchtower-pull-map` and skip step 1.

To issue new passwords later, or to set an expiry, use `az acr token credential generate` (see `--help` for the options). If an expiry is set, add a reminder: when the password expires, Watchtower stops updating containers and logs authentication errors.

## Option B: service principal with the AcrPull role

```bash
az ad sp create-for-rbac \
  --name watchtower-acr-pull \
  --scopes $(az acr show --name acrkielweupoc --query id --output tsv) \
  --role acrpull
```

The output contains `appId` (use it as the username) and `password`. This role grants pull access to the whole registry. Service principal secrets expire (typically after one year), so note the expiry date.

An ACR admin user also works, but it is shared, has push rights and is not recommended.

## Create the config file

Use a dedicated Docker config directory so that no credential helper from the user's normal Docker setup is involved. Watchtower inside the container cannot use host credential helpers, so the password must be stored in the file itself.

```bash
mkdir -p /home/kielboss/.docker-watchtower
chmod 700 /home/kielboss/.docker-watchtower

echo '<token-or-sp-password>' | \
  DOCKER_CONFIG=/home/kielboss/.docker-watchtower \
  docker login acrkielweupoc.azurecr.io \
  --username <token-name-or-appId> \
  --password-stdin

chmod 600 /home/kielboss/.docker-watchtower/config.json
```

Docker prints a warning that the credentials are stored unencrypted. That is expected here.

Alternatively, write the file by hand:

```bash
echo -n '<username>:<password>' | base64 -w0
```

and paste the result into the `auth` field of the JSON shown above.

Make sure `DOCKER_CONFIG_FILE` in `.env` points to this `config.json`.

## Test and apply

Check that the credentials can pull from the registry:

```bash
DOCKER_CONFIG=/home/kielboss/.docker-watchtower \
  docker pull acrkielweupoc.azurecr.io/kiel-sealevel-cms:staging
```

Recreate Watchtower so it picks up the file. Recreating is more reliable than restarting if the file was replaced rather than edited in place:

```bash
docker compose --env-file .env -f watchtower/compose.yaml up -d --force-recreate
docker logs --tail 20 watchtower-staging
```

Expect `Update session completed ... failed=0 ... scanned=2`. Authentication problems show up as errors in these logs.

To rotate credentials, repeat the steps above and recreate both Watchtower containers.

## Host login for manual pulls

The first `docker compose pull` or `up` on a new VM, and any manual pull, runs as the VM user and uses that user's own Docker login. Log in once with the same token or service principal:

```bash
docker login acrkielweupoc.azurecr.io --username <token-name-or-appId>
```

## Other container registries

Watchtower is not tied to ACR. Any registry that supports `docker login` works the same way: run `docker login <registry-host>` with a pull-only credential against the dedicated config directory, and the resulting `config.json` can hold several registries at once. Typical choices:

| Registry | Username | Password |
|---|---|---|
| Docker Hub | Docker Hub user | Access token with read-only scope |
| GitHub Container Registry (`ghcr.io`) | GitHub user | Personal access token with `read:packages` |
| GitLab registry | Deploy token username | Deploy token with `read_registry` |

Then update `ACR_REGISTRY` (and image names, if they differ) in `.env`.

Exception: registries that issue short-lived tokens, such as AWS ECR (tokens last 12 hours), cannot use a static `config.json`. They need a credential helper or a periodic token refresh.

---

# 19. Rebuilding From Scratch

Checklist for recreating the whole setup on a new VM. The persistent data (databases, media) is **not** recreated by this procedure: there are no backups yet (section 13).

1. **Provision the VM** (Ubuntu) in Azure, with the DNS name label `kiel-sealevel` in West Europe, so the hostname is `kiel-sealevel.westeurope.cloudapp.azure.com`. In the network security group allow inbound `80`, `443` and `8443`.
2. **Install Docker Engine and the Compose plugin.** Add the deploy user to the `docker` group.
3. **Clone this repository** to `~/kiel-sealevel-infra`.
4. **Create `.env`** from the template in section 18. Restore the original secrets from the secure secret store. Set `chmod 600 .env`.
5. **Create the Watchtower credentials file** (section 18) and log in to the registry as the deploy user.
6. **Create the networks and volumes** (section 4).
7. **Start the services** in order: Azurite, CMS, Frontend, Caddy, Watchtower (section 4).
8. **Wait for certificates.** Caddy requests Let's Encrypt certificates on the first request. Ports `80` and `443` must be reachable, and the DNS name must resolve to the VM.
9. **Restore data**, if backups exist. On an empty database, open `/cms/admin` and create the first admin user for each environment.
10. **Verify** with the checks in section 14.

Notes:

- On a fresh Azurite volume, the Strapi provider creates the `kiel-cms` container on the first upload with public `blob` access, so the fix in section 17 is not needed.
- If the original secrets are not available, the new environment starts empty. Data from an old database or from encrypted fields cannot be used with new secrets.
- Keep the `myapp_caddy_data` volume when moving to a new host if possible. Without it, Caddy requests new certificates, which is subject to Let's Encrypt rate limits.

---

# 20. Healthchecks for Azurite and Caddy

Azurite and Caddy have no healthcheck in their images, so `docker ps` shows no health status for them. The checks below are defined in the compose files. They give a health signal in `docker ps` and allow `depends_on: condition: service_healthy` to be used later.

## Azurite

The Azurite image has no `curl` or `wget`, but it includes Node. The check opens a TCP connection to the blob port. Add it to both Azurite services in `azurite/compose.yaml`:

```yaml
    healthcheck:
      test:
        - CMD
        - node
        - -e
        - "require('net').connect(10000,'127.0.0.1').on('connect',()=>process.exit(0)).on('error',()=>process.exit(1))"
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
```

This only proves that the port accepts connections, which detects a crashed or hung process. It does not validate storage operations. An anonymous HTTP request to the service root returns `400`, and a meaningful request needs a signed call or a public blob.

## Caddy

The `caddy:2` image includes BusyBox `wget`, and the Caddy admin API listens on `localhost:2019` inside the container. Add this to `caddy/compose.yaml`:

```yaml
    healthcheck:
      test:
        - CMD-SHELL
        - wget -q --spider http://127.0.0.1:2019/config/ || exit 1
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
```

The admin endpoint is not published on the host (only `80`, `443` and `8443` are), so it stays internal. The check confirms that Caddy is running and has a loaded configuration. It does not confirm that every upstream (CMS, frontend, Azurite) is reachable.

## Applying the changes

Healthchecks are part of the container configuration. Watchtower does not apply them, and a plain restart does not either. Recreate the containers:

```bash
docker compose --env-file .env -f azurite/compose.yaml up -d
docker compose --env-file .env -f caddy/compose.yaml up -d
```

Compose recreates only the services whose configuration changed. This causes a few seconds of downtime: media is unavailable while Azurite restarts, and all traffic is interrupted while Caddy restarts. Do it in a quiet moment.

## Verification

After about 30 to 40 seconds, every container should show `(healthy)`:

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}'
```

If a container shows `(unhealthy)`, inspect the last check results:

```bash
docker inspect azurite-staging --format '{{json .State.Health}}'
docker inspect caddy-rp --format '{{json .State.Health}}'
```
