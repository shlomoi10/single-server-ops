# Verification checklist

Check only a system you are authorized to inspect. Keep actual addresses and credentials in the private inventory. Record the vantage point, time, and result for each check. A failed probe is not necessarily proof of a firewall rule: confirm that the service works from the intended path and review the rules at each layer.

## Network and access

| Vantage point | Check | Expected result |
| --- | --- | --- |
| Outside the tailnet | Open the normal public hostname over HTTPS and request the uncached readiness route through Cloudflare | Valid edge TLS, exact HTTP `200`, and the agreed readiness body from the intended origin; a redirect, generic `200`, or cached page does not count |
| Outside the tailnet | Connect directly to each assigned public origin address on TCP `80` and `443`, preserving the intended hostname/SNI when testing HTTPS | No TCP connection from an ordinary Internet source. A `403` or a TLS error from Nginx means the network layer still let the connection through |
| Outside the tailnet | Check the known SSH port and any known app, database, cache, or monitoring host ports on the same addresses | No TCP connection. Verify both IPv4 and IPv6 or record why IPv6 is not assigned |
| Provider and host rule views | Compare both attached, effective firewall policies against Cloudflare's current published ranges and the [firewall matrix](access-and-network.md#firewall-policy) | Both layers independently enforce the intended source restriction. An external block alone only proves that at least one layer stopped the traffic |
| Authorized tailnet client | Start a fresh key-authenticated OpenSSH session, check the pinned host identity, then try an approved loopback forward if needed | Named operator can connect; forwarded private service still requires its own authentication |
| Restricted tailnet identity | Verify the identity cannot reach the production SSH port unless granted, and that the CI identity cannot reach unrelated devices or services | Denied where not granted; CI is limited to the intended host and release trigger |
| VPS and Compose | Inspect listeners (`ss -lnt`), Compose port mappings (`docker compose ps`), Nginx config, and effective Docker/Tailscale/UFW rules | App upstreams are loopback-only; no unintended service listeners on public or tailnet addresses |
| Certificate renewal | Verify renewal timer, recent result, and a renewal dry run when authorized | Origin certificate renews without changing the firewall; expiry is monitored |
| Origin TLS and Cloudflare | When zone identity is required, review its AOP configuration and exercise the HTTPS listener in a controlled environment | Nginx accepts the dedicated Cloudflare client identity and rejects missing or untrusted certificates; ordinary direct network access is still blocked |

Do not temporarily open either firewall to prove the other works. Verify layered enforcement by inspecting each layer and, when available, using its counters or deny logs. Use bounded timeouts and read-only requests for network checks.

### Compare the edge and direct origin

Serve a short, non-sensitive, single-line readiness response, return a non-200 status when not ready, and set `Cache-Control: no-store`. Configure a Cloudflare cache bypass for this path and verify the path is not served from cache. Do not expose dependency details or private version identifiers in the readiness body; verify the expected release digest separately on the host.

From an authorized external client, set `WEB_HOST`, `READINESS_PATH`, and `EXPECTED_READINESS_BODY` from the private inventory. Check the public path without following redirects:

```sh
(
  : "${WEB_HOST:?set the approved hostname}" \
    "${READINESS_PATH:?set the uncached readiness path}" \
    "${EXPECTED_READINESS_BODY:?set the expected body}"
  body_file=$(mktemp) || exit 1
  trap 'rm -f -- "$body_file"' EXIT
  status=$(curl --noproxy '*' --connect-timeout 5 --max-time 10 \
    --silent --show-error --output "$body_file" --write-out '%{http_code}' \
    "https://${WEB_HOST}${READINESS_PATH}") || exit 1
  if [ "$status" != 200 ] || [ "$(cat "$body_file")" != "$EXPECTED_READINESS_BODY" ]; then
    printf 'Unexpected readiness status or body (HTTP %s)\n' "$status" >&2
    exit 1
  fi
)
```

For the separate negative check, set `ORIGIN_ADDRESS` to an approved public origin address (wrap an IPv6 address in brackets for `--resolve`). Use the same hostname and path:

```sh
curl --noproxy '*' --connect-timeout 5 --max-time 10 \
  --resolve "${WEB_HOST}:443:${ORIGIN_ADDRESS}" \
  --verbose --output /dev/null "https://${WEB_HOST}${READINESS_PATH}"
```

Check that the TCP connection itself is blocked or refused; do not count a failure **after** connection as a pass. Review direct port `80` too, including when the origin has no HTTP listener. Keep verbose output private because it contains infrastructure details.

## Operations

- **Accounts and container privileges:** verify root cannot log in over SSH, root has no usable password, key-only auth is effective, operator and CI permissions differ, and app processes run as non-root. Confirm a named operator's elevation path and the independent recovery path.
- **Release:** verify the manual trigger, required CI checks on the exact revision, and absence of an unchecked production path or push-triggered release. Record the running image digest, systemd unit result, readiness, and last compatible rollback artifact.
- **Backup:** verify the last scheduled daily run and the age and integrity of its encrypted off-host copy for each authoritative store. Check the stale-backup alert and evidence from the last [clean-VPS recovery drill](backup-and-recovery.md#clean-vps-recovery-drill).
- **Monitoring:** verify an independent public HTTPS probe, host and container telemetry, and an alert path that reaches the designated test destination. Check that dashboards and exporters are not public.
