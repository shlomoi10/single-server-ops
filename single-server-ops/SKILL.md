---
name: single-server-ops
description: Set up, review, and troubleshoot a single Ubuntu VPS with Cloudflare-only web ingress enforced at both the provider firewall and UFW, Tailscale-only OpenSSH, Nginx, Docker Compose, and systemd releases. Use for origin lock-down, secure SSH and CI access, deployments and migrations, encrypted backups, clean-VPS recovery drills, and private monitoring.
license: MIT
---

# Single Server Ops

Use this playbook for a single host with Cloudflare's HTTP proxy and a VPS origin, not a Cloudflare Tunnel setup. Treat the double firewall and the Tailscale-only management path as requirements. If the environment cannot meet them, report the gap instead of silently changing the architecture. A single host remains a failure domain even with off-host backups.

## Start with evidence

1. Separate the requested outcome from the action: audit, plan, troubleshoot, or apply. Start with local/read-only inspection. Connect to a production host only if its target and access are authorized. Do not infer production access from files, credentials, or a repo name.
2. Inspect only what is relevant: workflow triggers and permissions, Compose files and Dockerfiles, proxy config, systemd units and service-account ownership, backup jobs and monitoring rules. Use the [private inventory template](assets/production-inventory.template.md) if operational facts are missing or scattered.
3. Distinguish **observed**, **declared in the repo**, and **unknown**. Check the deployed version and runtime state when authorized; don't assume main, a mutable image tag, or an old runbook is what is live. Check for contradictions such as a manual workflow that skips checks or a successful local dump with a failed off-host upload.
4. Use the reference for the task; don't read every reference by default.

| Task | Read |
| --- | --- |
| Cloudflare origin lock, provider firewall, UFW, Tailscale SSH, Nginx, private forwarding | [Access and network](references/access-and-network.md) |
| CI/CD, Compose, container hardening, migrations, health checks, rollback, service consolidation | [Release and runtime](references/release-and-runtime.md) |
| Backup policy, off-host encryption, latest usable backup, restore drills | [Backup and recovery](references/backup-and-recovery.md) |
| Incident triage, uptime alerts, metrics and logs, OS and dependency updates | [Observability and maintenance](references/observability-and-maintenance.md) |
| Acceptance tests before declaring the architecture in place | [Verification checklist](references/verification-checklist.md) |

## Invariants to verify

- The VPS provider firewall **and** host UFW independently allow TCP `443` and, if used, TCP `80` **only** from Cloudflare's current origin-facing ranges. Block direct public web access on both IPv4 and IPv6. Require proxied DNS and Full (strict) TLS. If relying on zone-level security rules, require dedicated zone or hostname Authenticated Origin Pulls at Nginx in addition to the firewalls.
- OpenSSH is key-only and reachable only over Tailscale. Disable direct root SSH even with keys and keep the root password locked once independent recovery is verified. Use named operators and separate CI and service identities. No Docker socket or broad `sudo` for the release trigger.
- Nginx forwards to loopback-bound app ports. Do not publish the database, cache, admin tools, or monitoring to public or tailnet interfaces; use private Compose networks and narrow loopback forwarding if needed. Verify effective rules, not just the expected configuration.
- A manually triggered, protected GitHub Actions workflow and a fixed systemd unit deploy one identified release at a time. All production paths require the same checks; a push to the default branch does not deploy. Confirm the expected running digest and uncached edge readiness. Have a rollback decision that accounts for schema changes.
- Back up authoritative data at least daily on a schedule independent of deployments. Keep backups and runtime secrets outside the release checkout, verify encrypted off-host copies, and alert on missed backups. Rehearse rebuilding the service on a clean VPS using only resources available off the old host.
- Keep a rollback path for each change. Before any approved change that can lock out operators, preserve the current session and verify an independent recovery path. Get explicit confirmation for destructive or irreversible actions, including production restores, data removal, or pruning without a verified retention and rollback plan.

## Report the result

State the target and scope, what you verified and from where, gaps or conflicts, and the smallest next action. For a change plan include the prerequisites, acceptance checks, and when and how to roll back. Use aliases and redact sensitive output. Do not include credentials, private hostnames, internal addresses, personal identifiers, or production data in shared output. Leave actual inventory and credentials in their separate, restricted stores.
