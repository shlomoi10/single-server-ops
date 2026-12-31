# Access and network

## Firewall policy

Set a default-deny policy for unsolicited public ingress at **both** layers. The VPS provider firewall sits outside Ubuntu; UFW is the host firewall. Configure and verify both independently. The provider sees the encrypted Tailscale transport, not the SSH connection inside it.

| Traffic | VPS provider firewall | Ubuntu/UFW and service policy |
| --- | --- | --- |
| Origin HTTPS, TCP `443` | Allow only Cloudflare's current IPv4/IPv6 origin-facing source ranges | On public ingress, allow only the same source ranges; Nginx terminates TLS |
| Origin HTTP, TCP `80` | If needed, allow only the same Cloudflare source ranges; otherwise deny | If needed, allow only the same ranges; otherwise deny and do not listen. Prefer HTTP-to-HTTPS redirection at Cloudflare |
| SSH, TCP `22` | Deny on public ingress for every source | No public or LAN SSH; restrict OpenSSH to the Tailscale interface/path and authorize identities in the tailnet policy |
| Tailscale transport | No public inbound UDP required for relay operation; a direct transport exception is optional | Ensure required outbound connectivity and stateful replies. If needed, document and test a transport-only UDP exception at both layers; it is not an SSH exception |
| App, DB, Redis, dashboards and exporters | Deny public ingress | Private Compose networks or explicitly loopback-only mappings; no direct access over public or tailnet interfaces |

Retain established return traffic and required network control traffic, such as essential ICMPv6, according to your provider and host rules. Use the [official Cloudflare IP list](https://www.cloudflare.com/ips/) as the source of truth; never copy a static list from a tutorial. Check that both firewalls are attached to the right host/interfaces, cover the intended address families, and contain no broader rule that overrides the restriction. Track changes to the published ranges. Review diffs, keep a last-known-good list, and verify both layers together after updates. If the provider cannot represent the complete rule set, report the limitation; do not fall back to allowing web traffic from anywhere.

## Cloudflare and Nginx

- Mark every public web hostname as proxied in Cloudflare DNS. Review alternate names and DNS-only records so none inadvertently advertise a direct web endpoint. The firewall must still block access even if the origin IP is known.
- Set Cloudflare to [Full (strict)](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/) and install a valid hostname-matching origin certificate in Nginx. Use modern TLS (normally TLS 1.2 and 1.3). For Let's Encrypt, use [DNS-01](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge) with a token restricted to the necessary DNS zone and permissions. Test scheduled renewal without opening the origin to the Internet.
- Configure Nginx to serve only intended hostnames. If restoring visitor IPs, trust `CF-Connecting-IP` only from Cloudflare source ranges using Nginx's [real IP module](https://nginx.org/en/docs/http/ngx_http_realip_module.html). Have Nginx set the forwarded headers the app trusts; do not pass through arbitrary client-supplied proxy headers. Apply edge protections such as rate limits on sensitive routes as appropriate, without treating an IP header as authentication.
- Cloudflare IPs are shared across customers. If you rely on your zone's WAF, rate limits, or visitor-IP headers for security decisions, require [Authenticated Origin Pulls](https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/) at zone or hostname level with a dedicated client certificate. Configure Nginx to require and verify that identity; use a dedicated CA or narrowly validate the allowed certificate identity. The shared global certificate cannot prove traffic passed through your zone. Keep both firewalls in place.
- Redirect browser HTTP to HTTPS at Cloudflare and leave origin port `80` closed by default. If an approved exception needs port `80`, keep the same Cloudflare-only allowlist at both firewalls and serve redirects only, not application traffic. During an authorized AOP rollout, verify the expected Cloudflare certificate before enforcing it, then verify Nginx rejects missing or untrusted client certificates in a controlled environment. Track AOP client certificate expiry and rotation separately from the origin server certificate.

## Accounts and host access

| Identity | Intended access |
| --- | --- |
| Host `root` | No direct SSH, even with a key, and no usable root password. Use privileged recovery through the provider console or rescue mechanism, not a standing root login. |
| Named operator | Individual SSH key or certificate over Tailscale. Use `sudo` from the named account for administration, according to its role. |
| CI release account | Separate key and tailnet grant, no password login, only the approved release trigger. No Docker access, port forwarding, general-purpose shell, or unrestricted elevation. |
| Application and database | Non-login service identities with only their own runtime files, sockets, and database privileges. Use distinct application and migration/administration database roles where supported. |
| Backup job | Separate identity with the reads needed to produce a backup and the writes needed for the backup destination. Do not reuse application, CI, or operator credentials. |

- Verify out-of-band recovery and a working named operator with `sudo` before locking the root password or changing access. Set `PermitRootLogin no`, `PasswordAuthentication no`, and `KbdInteractiveAuthentication no` for OpenSSH; enable public-key authentication and verify effective policy, including `Match` blocks and included files. This does not disable authorized `sudo` or provider recovery.
- Use ordinary OpenSSH **over the tailnet**. This does not require enabling the separate Tailscale SSH feature. Restrict the path with [Tailscale grants](https://tailscale.com/docs/features/access-control/grants/grants-explained) and host ingress policy; if binding OpenSSH to a tailnet address, verify it still starts correctly after a reboot and after `tailscaled` is delayed. Check all matching grants: a narrow grant does not cancel a broader grant.
- Give the [GitHub Actions runner](https://tailscale.com/docs/solutions/connect-github-cicd-workflows-to-private-infrastructure-without-public-exposure) an ephemeral, tagged Tailscale identity authorized only to reach the intended host's SSH port, and a separate OpenSSH release account. Pin the server host key or expected fingerprint from an independently trusted source. If fetching keys with `ssh-keyscan`, compare them to that source and fail closed on mismatch. Rotate keys deliberately.
- Review the effective packet rules, including [Tailscale's netfilter chains](https://tailscale.com/docs/reference/netfilter-modes) and [Docker's port publishing rules](https://docs.docker.com/engine/network/packet-filtering-firewalls#docker-and-ufw). A UFW rule listing alone cannot establish what is reachable. Do not add a blanket tailnet allow rule or change netfilter mode just to make a connection work.
- Enforce the CI account's restriction on the server, for example with an OpenSSH forced command, forwarding disabled, and no PTY. The wrapper must not evaluate arbitrary client input. Keep the unit, wrapper, and privileged inputs under trusted ownership, including parent directories. Do not give the account Docker group membership or socket access. If `sudo` is used, allow only the exact trigger with no wildcard arguments; expose restricted status output separately if required.
- App processes and database services use separate non-login identities. Keep registry pull credentials read-only and separate from CI publishing credentials. Keep credentials out of tracked files, build args, images, and command output.

## Private services

- The host Nginx upstreams are loopback-only. Other containers use Compose service DNS names and container ports. Do not use a bare `HOST_PORT:CONTAINER_PORT` mapping; that can listen on every interface. Publish only the services required by host Nginx or by an approved SSH forward. Check explicit bindings, Docker networking mode, and effective IPv4/IPv6 exposure.
- An authorized operator connects to PostgreSQL, dashboards, or similar tools via SSH forwarding over Tailscale, not by opening their ports on the tailnet or the Internet. For example, when PostgreSQL already has an approved loopback listener and the operator is allowed to forward:

  ```sh
  ssh -N -o ExitOnForwardFailure=yes \
    -L 127.0.0.1:15432:127.0.0.1:5432 operator@TAILNET_HOST
  ```

  Substitute `TAILNET_HOST` with a private Tailscale hostname or address from your inventory. The client connects to `127.0.0.1:15432` using separate database credentials. Limit allowed forwarding destinations; the CI release account does not need forwarding.

## Change order

1. Verify the provider console and preserve the current session and working rules. Before removing any existing path, connect over Tailscale from a second authorized client using the pinned host identity.
2. Verify the Cloudflare DNS, origin certificate, and Nginx route. Build and review allowlists at both firewalls before taking away any broader rule. Validate candidate OpenSSH and Nginx configs, for example with `sshd -t` and `nginx -t` in the intended environment.
3. Apply approved changes one layer at a time, checking a fresh edge request and a new private SSH connection after each change. Remove broader rules and run every relevant test in the [verification checklist](verification-checklist.md).
4. If the private path fails, use the verified console to recover without enabling public SSH. If an edge check fails, restore the last verified policy or isolate the faulty layer through the console; do not switch DNS to unproxied or open the web ports to the Internet as a shortcut.
