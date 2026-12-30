# Ampache image implementation

## Service behavior

The image runs the Ampache 8.5.0 PHP 8.5 release on Alpine with Apache,
PHP-FPM, and MariaDB. Apache serves `/usr/local/share/ampache/public` on
port 80. The first browser visit opens the Ampache installer. MariaDB creates
the `ampache` database and application account during startup.

The image stores persistent configuration in `/config` and database state,
logs, and user media in `/data`. It does not require privileged container
mode. Mount a music library read-only at `/media` and add that path as a
catalog in Ampache.

## Build-time setup

`Dockerfile` and `.env.scripts` are generated with `gen-dockerfile`; app-specific
configuration remains in this repository. Build scripts under
`rootfs/root/docker/setup/` install system packages, copy staged service
configuration, verify and unpack the pinned upstream Ampache release, then
remove build-only state. `05-custom.sh` pins Ampache 8.5.0's PHP 8.5 archive
and verifies its SHA-256 before extraction.

## Runtime services

- `09-mariadb.sh` initializes `/data/db/mariadb`, starts MariaDB on its local
  socket, creates the application database and account, and persists generated
  credentials under `/config/secure/auth/`.
- `99-ampache.sh` initializes persistent Apache and PHP configuration, waits
  for MariaDB, validates Apache's configuration, and links Ampache's generated
  `ampache.cfg.php` into `/config/ampache/`.
- `start-ampache` starts PHP-FPM 8.5 and Apache. It exits if either process
  exits, so the service monitor can report a failed web stack.

## Configuration paths

| Service | Container path | Persistent path |
|---|---|---|
| Apache | `/etc/apache2` | `/config/apache2` |
| PHP 8.5 | `/etc/php85` | `/config/php85` |
| MariaDB | `/etc/my.cnf.d` | `/config/my.cnf.d` |
| Ampache | `/usr/local/share/ampache/config/ampache.cfg.php` | `/config/ampache/ampache.cfg.php` |

## Completion checks

A release is complete only after both `linux/amd64` and `linux/arm64` images
build, a fresh container becomes healthy, the web installer responds over
HTTP, MariaDB accepts local connections and contains the `ampache` database,
and a restart retains database and app configuration. Run the repository's
script syntax and lint gates before committing.
