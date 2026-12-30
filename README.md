## 👋 Welcome to ampache 🚀  

A self-contained Docker image for [Ampache](https://ampache.org/), the open-source web-based music streaming server. Bundles Apache 2, PHP 8.5 via PHP-FPM, MariaDB, and Ampache itself. First run opens the Ampache web installer at `http://localhost:80/`.
  
  
## Install my system scripts  

```shell
 sudo bash -c "$(curl -q -LSsf "https://github.com/systemmgr/installer/raw/main/install.sh")"
 sudo systemmgr --config && sudo systemmgr install scripts  
```
  
## Automatic install/update  
  
```shell
dockermgr update ampache
```
  
## Install and run container
  
```shell
mkdir -p "$HOME/docker/ampache/config" "$HOME/docker/ampache/data"
docker run -d \
  --restart unless-stopped \
  --name ampache \
  --hostname ampache \
  -e TZ="${TZ:-America/New_York}" \
  -v "$HOME/docker/ampache/config:/config" \
  -v "$HOME/docker/ampache/data:/data" \
  -p 80:80 \
  casjaysdevdocker/ampache:latest
```
  
## via docker-compose  
  
```yaml
services:
  ampache:
    image: casjaysdevdocker/ampache:latest
    container_name: ampache
    hostname: ampache
    environment:
      TZ: America/New_York
    volumes:
      - ./ampache/data:/data
      - ./ampache/config:/config
    ports:
      - "80:80"
    restart: unless-stopped
```
  
## Environment variables  

| Variable | Default | Description |
|----------|---------|-------------|
| `TZ` | `America/New_York` | Container timezone (sets PHP date.timezone) |
| `MARIADB_ROOT_USER_NAME` | `root` | MariaDB root username |
| `MARIADB_ROOT_PASS_WORD` | `random` | MariaDB root password (auto-generated if `random`) |
| `MARIADB_USER_NAME` | `ampache` | MariaDB application username |
| `MARIADB_USER_PASS_WORD` | `random` | MariaDB application password (auto-generated if `random`) |
| `DATABASE_CREATE` | `ampache` | MariaDB database name to create |
| `HOSTNAME` | `ampache` | Container hostname used in Apache vhost |
| `DEBUGGER` | _(unset)_ | Set to `on` to enable bash `set -x` debugging |

Passwords generated on first run are saved to `/config/secure/auth/` and reused on restart.

## First run

Open `http://localhost/`; Ampache redirects to its web installer. The MariaDB
`ampache` database and user are created automatically. The generated user password
is stored in `/config/secure/auth/user/mariadb_pass`. Complete the installer to create
the Ampache administrator account. The image healthcheck waits for HTTP to respond.
  
## Volumes  

| Path | Purpose |
|------|---------|
| `/config` | All user-editable config files (Apache 2, PHP 8.5, MariaDB, Ampache) |
| `/data` | MariaDB data (`/data/db/mariadb`), logs (`/data/logs/`), and media library |

## Ports  

| Port | Protocol | Description |
|------|----------|-------------|
| `80` | HTTP | Ampache web UI and API |
| `443` | HTTPS | Available when SSL is enabled via `/config/enable/ssl` |

Mount music at `/media` (read-only is recommended) and add `/media` as an Ampache catalog.

## Get source files  
  
```shell
dockermgr download src casjaysdevdocker/ampache
```
  
OR
  
```shell
git clone "https://github.com/casjaysdevdocker/ampache" "$HOME/Projects/github/casjaysdevdocker/ampache"
```
  
## Build container  
  
```shell
cd "$HOME/Projects/github/casjaysdevdocker/ampache"
buildx 
```
  
## Authors  
  
🤖 casjay: [Github](https://github.com/casjay) 🤖  
⛵ casjaysdevdocker: [Github](https://github.com/casjaysdevdocker) [Docker](https://hub.docker.com/u/casjaysdevdocker) ⛵  
