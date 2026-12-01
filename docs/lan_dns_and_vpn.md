# LAN names and VPN access (.local and home.arpa)

Every LAN service answers on two names: `<name>.local` (the original) and `<name>.home.arpa` (RFC 8375, the
home-network domain). Only `home.arpa` works over the VPN. `.local` is reserved for mDNS (RFC 6762), so a device
on Tailscale never asks a unicast DNS server for it. Set up 2026-11-28. `.local` stays until the user decides to
drop it.

## How a name resolves

| Piece | Where | What it does |
|---|---|---|
| `coredns-local` | `dns/dns.yaml`, LoadBalancer `192.168.0.61`, one replica, Reloader restarts it on zone edits | serves one zone per `.local` service plus one consolidated `home.arpa` zone (`db.home.arpa`); everything else goes upstream |
| Traefik LAN | `192.168.0.60` | most records point here; the Ingress Host decides the service |
| Other LoadBalancers | `.62`/`.63` (scrape-stack gRPC), `.70`/`.71`/`.72` (pub-sub UDP, MQTT, NTRIP) | explicit A records in both zones |
| Tailscale subnet router | `tailscale/` (node `home-k8s`, advertises `192.168.0.0/24`) | puts LAN IPs in reach of tailnet devices |
| Tailscale split DNS | **Tailscale admin console, not git** (set by the user 2026-11-28): `home.arpa` → `192.168.0.61` | tailnet devices ask coredns-local for `home.arpa` names |

Verified 2026-11-28 from the laptop over Tailscale: all 33 `home.arpa` hosts returned the same HTTP status as their
`.local` twins.

## Ingresses answer on both names

Charts derive the `home.arpa` host from the `.local` one instead of taking a second value, so the two can't drift.
`<x>.local` becomes `<x>.home.arpa`, and any other host (e.g. `*.danwils.com`) is left alone:

```yaml
{{- $lanHost := .Values.ingress.host }}
{{- range $host := (hasSuffix ".local" $lanHost | ternary (list $lanHost (printf "%s.home.arpa" (trimSuffix ".local" $lanHost))) (list $lanHost)) }}
  - host: {{ $host }}
    ...   # use $.Values inside the range
{{- end }}
```

Done in photo-dump, gyopart, scrape-stack, build-sim, web-workflows and robo-services (registry). In this repo, it's
done in the plain manifests: argocd-server (applied by hand), homepage, monitoring (alertmanager, prometheus),
pub-sub (iggy, iggy-web) and searxng (`search.home.arpa`).

Anything that names its own origin needs both hosts:
- ArgoCD `argocd-cm` `additionalUrls` (applied by hand).
- The argocd authentik blueprint's redirect URI (force a reload with `ak apply_blueprint`).
- Homepage's `HOMEPAGE_ALLOWED_HOSTS`.
- Iggy's `IGGY_HTTP_CORS_ALLOWED_ORIGINS_1`, and iggy-web's `PUBLIC_IGGY_API_URL` (now the home.arpa API).
- gyopart's `CORS_ORIGINS`.
- photo-dump dev's authentik callback and logout URIs (`authentik/blueprints/photo-dump.yaml`). The app returns a
  sign-in to the host it started on (`OIDC_ALT_HOSTS`): the sign-in state is in a cookie that belongs to one host.

Homepage links use `home.arpa`, so the dashboard works on the LAN and over the VPN alike.

Adding a service: the checklist is `docs/operating_standard.md` S5.
