# Single Server Ops

An [Agent Skill](https://agentskills.io/specification) for setting up, reviewing, and operating a production web application on one Ubuntu VPS. It documents a specific reference architecture, not an installer:

```text
Visitors -> Cloudflare HTTP proxy -> VPS provider firewall -> UFW -> Nginx -> private Compose services
Operators and release CI -> Tailscale -> OpenSSH -> named operator or dedicated release account
```

- **Website:** only Cloudflare's published IPv4 and IPv6 ranges can reach the origin's web ports. The VPS provider firewall and UFW each enforce that restriction. Use Full (strict) TLS and authenticate your own Cloudflare zone at Nginx when relying on its edge security rules.
- **Administration:** OpenSSH is key-only and reachable only through Tailscale. Direct root login is disabled, the root password is locked, and operators, CI, application services, and backups have separate permissions.
- **Runtime and releases:** private Docker Compose services run hardened, minimal images with non-root app processes. A manually triggered GitHub Actions release must pass CI checks before a restricted systemd unit deploys the verified images.
- **Recovery:** scheduled daily backups are encrypted off-host and checked for freshness. Rehearse restoring the whole service to a clean VPS. Risky releases get a separate verified pre-change backup.

Read the [network policy](single-server-ops/references/access-and-network.md) for the firewall matrix and the [verification checklist](single-server-ops/references/verification-checklist.md) for tests from the public Internet, the tailnet, and the VPS. A single VPS is still a single point of failure.

## Example request

Try asking: "Review my VPS against this setup. Verify that HTTP only reaches the origin from Cloudflare at both firewalls, and that SSH works only over Tailscale." You can also ask for a release plan, a restore rehearsal, or help diagnosing an outage. The skill does not connect to production or change settings just because it was invoked.

## Keep deployment details private

Use the [inventory template](single-server-ops/assets/production-inventory.template.md) in an access-controlled location and verify it against your live deployment. This repository contains no credentials, live settings, site history, or production dumps. Do not commit a completed inventory or attach it to a public issue.

## License

[MIT](LICENSE).
