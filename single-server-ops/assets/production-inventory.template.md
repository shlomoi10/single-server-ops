# Private production inventory template

Fill this out in an access-controlled location outside the skill repository. Record secret references, never their values. Use the last-verified date and mark unknown or stale entries explicitly. This template is not authorization to access or change a host.

| Area | Record privately |
| --- | --- |
| Ownership | Environment and service alias, operator role, escalation channel, last verified |
| Host and access | OS/runtime, Tailscale device and grant references, OpenSSH identity and host-key verification source, provider console and second-session procedure |
| Public ingress | Proxied Cloudflare hostnames, Nginx virtual hosts, attached provider firewall and UFW policy, Cloudflare IPv4/IPv6 range source and last sync, TLS mode and renewal, AOP identity and rotation reference if required |
| Private services | Compose profiles, internal/loopback bindings and their purpose, optional admin forwarding |
| Release | Workflow trigger and required checks, protected environment, service/trigger identity, unit path reference, expected digest, lock, uncached readiness path and expected response, rollback reference |
| Runtime configuration | Config/secret manager references, rotation ownership, environment separation, persistent mounts |
| Data and backups | Authoritative stores, schedule and retention, RPO/RTO, off-host inventory and recovery-key references, last confirmed off-host copy and measured clean-VPS rehearsal |
| Monitoring | Internal and external probe paths, metric/log sources, authoritative alert route, retention, access method |
| Evidence and drift | Verified repo revision and/or deployed artifact, dated checks, differences from live state, obsolete instructions to retire |

Keep exact hostnames, account identifiers, access paths, and sensitive routing information in the restricted inventory only. When sharing findings, use role names and service aliases instead.
