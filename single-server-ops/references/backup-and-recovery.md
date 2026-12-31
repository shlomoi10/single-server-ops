# Backup and recovery

## Design for recovery

- Agree on RPO (acceptable data loss) and RTO (time to recover). Inventory authoritative stores: databases, persistent cache or queue data, uploads/object storage, and configuration or secret references needed to rebuild. An ephemeral cache usually does not need a backup. Note when separate stores must be recovered to a common point in time.
- Store local backups outside the deployment and build directories, with restricted access. Keep an encrypted copy off the host in a separate failure domain, including pre-release backups. An approved remote with client-side encryption, such as an rclone `crypt` remote, is one option. Compression is not encryption. Give backup jobs only required read/write access; consider retention protection or independent credentials so a compromised host cannot erase the only recoverable copy. Keep decryption keys recoverable separately from the backup job.
- Use the database engine's supported backup method; for PostgreSQL this may be a logical `pg_dump` or physical backups with WAL archiving if point-in-time recovery is required. Include roles, grants, and extensions via the chosen method or recreate them from reviewed configuration. For other stateful services, use their supported snapshot or persistence procedure; copying files that are still being written is not a consistency guarantee.
- Schedule an automatic backup at least daily, independent of deployments. Use a protected systemd timer or cron entry under the backup identity, monitor exit status, and record the schedule and time zone. Back up more frequently or use point-in-time recovery if the RPO requires it. A privileged scheduler must not run scripts or source config writable by the app or CI.
- Keep pre-change safety backups separate from scheduled backups but under the same encryption and verification policy. A deployment backup does not replace the daily job and must not hide a missed scheduled run.

## Verify the pipeline

1. Fail the job on dump, compression, or required upload failure. Check artifacts are nonempty, authenticate or verify their integrity, and inspect archive contents as appropriate. An archive listing alone is not a restore test.
2. Verify the uploaded object in the expected destination. Track local completion and confirmed off-host success separately. Publish the last successful off-host timestamp only after upload and verification; keep failures visible and do not overwrite the success timestamp on failure.
3. Alert on failed jobs, stale or missing success metrics, and missing expected stores. Track scheduled off-host completion independently of deployment backup success. For a daily job, alert when the scheduled copy misses its expected completion window, including a bounded grace period. Treat missing telemetry as unknown or failed, not healthy. Report backup size trends without exposing records, bucket names, or credentials.
4. Apply retention independently to local and off-host copies; do not remove the only good copy after a failed upload. Verify the procedure on the same account and environment as the scheduled job.

## Restore rehearsal

1. Select a recovery point and verify archive integrity, encryption-key access, versions, available disk, and the intended isolated destination. Confirm the tool can read the selected format (`pg_restore --list` for PostgreSQL archive formats; not for plain SQL).
2. Restore to an isolated environment first. Block emails, payments, external webhooks, and background dispatch. Preserve ownership and application-compatible database settings. Keep a safety backup of any target with data; do not overwrite production, flush a live datastore, or stop services as part of a rehearsal.
3. Check example record counts or invariants without exposing records, run a safe application smoke test, verify linked data and uploads, and record elapsed time and actual recovery point. Repeat after material schema, service, or storage changes.
4. For an actual recovery, document the selected point, expected loss, write freeze or cutover, and rollback before approval. Verify target identity again before restoring, and keep old data intact where possible until cutover is validated.

## Clean-VPS recovery drill

Treat the original host as unavailable. Rehearse on an approved disposable VPS using a recovery point allowed for that environment; use sanitized data when production data is not authorized. Do not repoint production DNS or reuse the production release credentials for the drill.

1. **Start the clock and find the inputs:** retrieve the off-host inventory and provisioning instructions, artifact references, archived configuration, encrypted backup, and recovery-key references. Record missing dependencies rather than retrieving anything from the old host.
2. **Rebuild the boundaries:** configure the provider firewall and UFW, enroll the new host in Tailscale, pin its new OpenSSH host key, and test named operator access and console recovery. Rebuild Nginx and the Compose networking. Use a separate authorized, proxied test hostname and the intended origin TLS policy without exposing restored data.
3. **Restore and start:** load recovery secrets from the approved store. Prepare the verified images and restore the related datastores and uploads at compatible recovery points. Block real outbound side effects and use test integrations before starting the app or workers. Verify runtime identities, mounts, and data with a non-destructive smoke test.
4. **Prove service recovery:** run the [network and operations checks](verification-checklist.md) against the drill environment. Verify uncached readiness through Cloudflare, private administration, backup scheduling, and monitoring. Note the achieved recovery point and the time from drill start to usable service. Compare against RPO and RTO, and record the steps that need improvement.
