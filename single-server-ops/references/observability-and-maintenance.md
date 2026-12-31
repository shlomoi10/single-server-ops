# Observability and maintenance

## What to observe

- Probe public HTTPS from outside the host's failure domain. Keep separate checks for edge reachability, application readiness, data dependencies, and expired certificates. A host probing its own public URL is useful for comparison but does not measure independent availability.
- Collect host capacity (disk space and inodes, memory, load), container health and restarts, request rate/error ratio/latency, last release result, backup freshness, and log collector health. Prefer simple actionable measures to many noisy alerts.
- The reference monitoring stack uses Prometheus for metrics, Grafana for dashboards, Loki for logs, and Grafana Alloy to collect logs. A blackbox exporter can provide synthetic checks; use an independent vantage point for external availability. Keep dashboards, collectors and exporters private; use loopback-only binding plus SSH forwarding over Tailscale for operator access. Preserve reviewed rules and dashboards in configuration where practical. Limit collector privileges, and bound retention without logging credentials, cookies, authorization headers, or unnecessary identifiers or query strings.

## Alerting and triage

- Use one authoritative notification path per alert, even if multiple systems can evaluate it. Set a clear owner, action, severity, and link to a private runbook. Test notification delivery only to a designated test channel.
- For intermittent probe failures, consider a rolling success ratio with a minimum sample count, a pending window, and recovery hysteresis. With Prometheus blackbox metrics, `avg_over_time(probe_success{job="blackbox"}[5m])` yields a per-series success ratio for the samples present. Choose the window and threshold using the real scrape cadence and incident tolerance. Handle `up` or missing samples separately; no data is not a healthy result. Keep immediate alerts where a single failed event truly needs action.
- Start triage with time, scope, and recent changes. Compare external probe, proxy, application, datastore, and host signals. For releases, use the unit's result and a bounded journal view; for Compose, use service status and recent logs. Don't dump full logs or configuration into chats. Correct the failing layer rather than restarting everything.
- When replacing a collector, test equivalent input, parsing, labels, redaction, checkpoint positions, and forwarding. Compare fresh entries and volume before retiring the old collector; avoid a silent ingest gap or double collection.

## Maintenance cadence

Review OS support, kernel/reboot requirements, container base images, app dependencies, CI actions, disk and log retention, certificates, SSH access, and backup freshness regularly. Use supported versions and staged security updates; treat package-update bots and scanners as inputs, not deployment approvals. Live kernel patching, where available, does not cover all updates or eliminate reboots.

Before disruptive maintenance, verify usable backup and independent console access and plan the window and rollback. Afterward confirm services return, public and private reachability still match policy, telemetry flows, and scheduled jobs resume. Update the private inventory with verified changes, not just intended ones.
