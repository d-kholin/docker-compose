# Pocket ID v2.19.3 -> v3.5.0

## Merge gate

Production Portainer stack `pocket-id` follows `main` with a five-minute Git polling interval. **Do not merge until the cache preparation below is complete, or Git auto-update has been paused through Portainer's supported UI/API.** If auto-update is paused, merging does not deploy; deploy manually only after preparation. Do not rely on finishing preparation within the polling window.

## Compose changes

- Pin `ghcr.io/pocket-id/pocket-id:v3.5.0`.
- Run explicitly as `1000:1000`, matching the measured owner of the production data volume. v3 defaults to `65532:65532`; `PUID` and `PGID` no longer select the runtime user.
- Preserve `pocket-id_data:/app/data` and add `pocket-id_cache:/app/cache`.
- Set `ALLOW_INSECURE_CALLBACK_URLS: "true"` to preserve existing non-localhost HTTP callbacks. This is a global compatibility exception, not a per-client restriction. Prefer HTTPS and remove the exception once those clients no longer need it.

## One-time preparation on the Docker host

These are maintenance actions, not commands automatically executed by this Compose file. Confirm the project name remains `pocket-id` and the existing data volume is `pocket-id_pocket-id_data` before deploying. Do not create a replacement data volume.

1. Validate a pre-v3 backup and retain the exact existing `ENCRYPTION_KEY` and v2 configuration privately. Do not print or commit environment contents. A v3 -> v2 rollback requires restoring pre-v3 data, not just changing the image tag.
2. Create the new cache volume if absent and initialize its owner **before the first v3 start**. For this production project:

   ```sh
   docker volume create pocket-id_pocket-id_cache
   docker run --rm --network none --user 0:0 \
     --mount type=volume,src=pocket-id_pocket-id_cache,dst=/cache \
     alpine:3.23.2 chown 1000:1000 /cache
   ```

   Verify `/cache` is writable as `1000:1000`. No recursive change to the production data volume is needed. Docker initializes an unprepared v3 cache volume to `65532:65532`, which is not writable by the explicitly selected user. If the cache already contains files, inspect their owners and correct only this cache as needed.
3. Remove obsolete `PUID` and `PGID` from the Pocket ID deployment environment through Portainer's supported settings. Preserve `ENCRYPTION_KEY`, HTTPS `APP_URL`, `TRUST_PROXY` and existing SMTP/MaxMind settings. Do not edit unrelated stacks or private environment files in Git.
4. Keep `SMTP_TLS=starttls`. With the existing `SMTP_HOST` environment variable and no `UI_CONFIG_DISABLED`, migration enables SMTP automatically; adding `SMTP_ENABLED=true` is optional. Environment-configured SMTP fields override and lock their UI settings in v3.
5. Allow the first start to download the pinned upgrade tool from GitHub. For an offline start, use the exact tool and checksum pinned by v3.5.0 and mount its gzip beside `/app/pocket-id`, per the upstream guide. Temporary/cache storage must permit executing the tool.

## Deployment and verification

After preparation and backup approval, merge and deploy through Portainer. Watch for `Upgraded to Pocket ID v3` and `The database is up to date`, and investigate cache/permission warnings even when health is green.

Verify:

- `/app/pocket-id healthcheck` passes.
- HTTPS discovery has the unchanged issuer and HTTPS endpoint URLs.
- Passkey admin sign-in and representative client logins work, including a client using the HTTP callback exception.
- SMTP delivery works; inspect application behavior without logging credentials.
- Users, passkeys, clients, groups and application assets remain present.

Restore the intended Git polling policy if it was paused. Future v3 backups must cover the complete data folder, including both `pocket-id.db` and `francis.db` consistently, plus the unchanged encryption key/private deployment configuration. Cache can be regenerated and need not be backed up.

## Preflight evidence

An isolated, network-disabled copy successfully migrated using explicit `1000:1000` and a correctly owned cache. Health and discovery passed; SQLite integrity and foreign-key checks passed for the main database; all 5 users, 7 passkeys, 22 clients and 8 groups retained their IDs. The submitted default-user configuration failed on data-directory permissions. An isolated run with the explicit user but an unprepared cache migrated while warning that GeoLite could not be moved due to permissions. Interactive passkey/SSO flows and SMTP delivery were not exercised by this isolated test.

Native custom-scheme callbacks and localhost/loopback HTTP callbacks remain supported. The existing AudioBookShelf `*` callback is accepted, but explicit callbacks would be safer. Backup validation remains an operator gate, not an assertion of this PR.

References: [upstream v3 upgrade guide](https://pocket-id.org/docs/setup/upgrade-to-v3), [v3.5.0 source](https://github.com/pocket-id/pocket-id/tree/v3.5.0).
