---
description: "Back up and restore Corvus: what lives in ./data, why the secrets folder matters, and how to download and restore a backup."
---

# Backup & restore

Everything Corvus needs lives in `./data`. **The most important part is `secrets/`**: it holds the
keys that decrypt MFA secrets and DNS tokens in the database.

## Download a backup

Open **Data retention → Backup & restore** and click **Download backup** (administrators, signed in
with a browser; API tokens can't download backups).

![Backup & restore](../img/backup.png){ .shot }

The file `corvus-backup-<version>-<time>.tar.gz` contains:

- `corvus.db`: a consistent copy of the settings database, taken while Corvus keeps running
- `secrets/`, `certs/` and `rules/`
- `manifest.json`: versions and a SHA-256 checksum for every file

Not included, because they are rebuilt or downloaded again: generated configuration versions,
traffic history, request logs, the country database and the entries of
[IP lists from a URL](../security/ip-lists.md#large-blocklists). After a restore those lists are
empty until they are downloaded again, automatically within about a minute.

!!! danger "The backup contains private keys"
    It includes certificate private keys and the data key. Store it encrypted and access-controlled.
    Every download is recorded in the audit log.

With PostgreSQL (`CORVUS_DB_URL`) the archive holds no database. Back the database up with
`pg_dump` and keep the dump together with the archive.

## Restore from the console

1. **Restore from a backup → Choose backup file → Upload and check** (at most 200 MB). The archive is
   verified (checksums, paths, database type) and a summary is shown.
2. **Restore on next restart** stages it. Nothing changes yet.
3. Restart the container:

    ```bash
    docker compose restart
    ```

On start, Corvus moves the current files to `./data/restore-backup-<time>/` and puts the backup in
their place. To roll back, stop the container and move those files back. If the staged files fail
their checks, the current state is kept and the files are moved to `./data/restore-failed-<time>/`
(see `docker compose logs`).

## Restore by hand

The archive layout is the data directory layout. On a new server, before the first start:

```bash
mkdir data && tar -xzf corvus-backup-….tar.gz -C data
docker compose up -d
```

## Move Corvus to a new server { #move-to-a-new-server }

Restoring the archive moves certificates, keys, rules, and configuration, but a clean migration
also depends on the compose file, environment variables, and network state around `./data`:

1. **Copy `docker-compose.yml` and environment variables too.** The backup archive does not
   include them. Keep `CORVUS_ADMIN_HOSTS`, `CORVUS_DB_URL`, `PUID`/`PGID`, published stream
   ports, and the external Docker networks that your backends share
   (see [Configuration](../reference/configuration.md)).
2. **Use the same Corvus image or a newer one.** Database migrations only move forward, so an older
   image cannot open a database created or migrated by a newer release
   (see [Upgrade](../getting-started/upgrade.md)).
3. **Extract into an empty `./data` directory before the first start.** With the default compose
   setup, the entrypoint fixes file ownership on startup using `PUID`/`PGID` (default `10001`).
   With [the hardened compose file](../reference/hardened.md) (`user: "10001:10001"`), `PUID`/`PGID`
   are ignored, so run `chown 10001:10001` on `./data` yourself before starting the container.
4. **Restore PostgreSQL separately when using `CORVUS_DB_URL`.** A PostgreSQL backup archive
   contains no database, and the console refuses restoring a backup made with a different database
   engine. Restore your `pg_dump` before starting Corvus.
5. **Ensure forward targets exist on the new host.** Backend containers must attach to the shared
   Docker network, host services pointed to `127.0.0.1` must listen on the new machine, and other
   upstream addresses must be reachable from the new server.
6. **Switch DNS and port forwarding, then stop the old server.** Because `certs/` travels in the
   backup, certificates do not need to be reissued. Stopping the old server avoids having both
   instances renew the same certificates and count against
   [Let's Encrypt rate limits](../reference/troubleshooting.md#acme-rate-limited).
7. **Know what starts empty.** Traffic statistics, request logs, and entries for
   [IP lists from a URL](../security/ip-lists.md#large-blocklists) are omitted from the archive
   (URL lists download again automatically within about a minute). To keep traffic history and logs,
   stop Corvus on the old host and copy the full `./data` directory instead of using the archive.
8. **Recover if your new IP is blocked by the admin allowlist.** If **Admin console allowed
   networks** does not include your address on the new network, start Corvus once with
   `CORVUS_ADMIN_ALLOW_ANY=1`, update the allowlist, then remove that variable.
