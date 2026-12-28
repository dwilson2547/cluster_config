# Operating standard: muting, parking and state outside git

How to mute an alert, park something that isn't live yet, keep state outside git, hold a deploy, and add a LAN
service. Written 2026-11-28 because each of these had been done several different ways, and one session could not
see what an earlier one had done. Agents follow this; deviations need the user's word.

## Why: what went wrong (analysis, 2026-11-28)

| Process | How it was done | Evidence | What went wrong |
|---|---|---|---|
| Muting a host that is off on purpose | Alertmanager silences, created by an earlier session; nothing recorded in git | silences `06935b67`, `18608f54` (Ampere, "back ~2026-11-29") | A later session didn't check the silences, assumed alerts were mailing, and added a permanent `null` route in git (`efc617f`). That route would have kept muting Ampere after it came back. Reverted in `bce23b6`. |
| Silencing a component that isn't deployed yet | `replicas: 0` with a "NOT YET LIVE" header saying when to enable it | `monitoring/manifests/router-monitoring.yaml` (mktxp) | Nothing went wrong. This is the pattern to copy. |
| Same, older | `replicas: 0` with no comment | `rtk-caster/deployment.yml` `rtk2go-relay` | There was no record of why it was off. The user knew (the base station firmware was never flashed), but no agent could. It now has a `PARKED:` line. Projects can pause for 6+ months, so the reason has to be in the manifest. |
| Turning off auto-sync | Turned off live (`automated.enabled: false`); git still says automated | `argocd/web-workflows.yaml` (app since moved out of Argo to the private container) vs the live Application (since deleted) | Drift with no reason recorded. Sessions found the app OutOfSync and had to work around it. The cause: on the desktop, auto-sync is turned off for an app's first deploy (user, 2026-11-28; the reason is forgotten). Git didn't set `enabled`, so the root app's merge kept the live `false`. Fixed 2026-11-28 with an explicit `enabled: true`; nothing was out of sync, so prod didn't change. |
| Manual sync | Declared in git (no `automated`) | `argocd/timescaledb.yaml` | Fine in itself, but `CLAUDE.md` said every app auto-syncs. |
| Holding a prod deploy | The user said so in chat ("don't deploy anything to prod yet") | photo-dump, 2026-11-28 | The hold existed only in that session. Another session bumping the tag would not have known about it. |
| Adding a LAN hostname | Learned by doing, across 7 repos | the home.arpa rollout, 2026-11-28 | Pieces were easy to miss: DNS records, the ingress twin, CORS and allowed-host env vars, homepage links. `search.home.arpa` had no DNS record at first. |

The common cause: state that lives outside git (silences, live Argo toggles, chat) and that no agent was told to
check.

## S0. Check the live state before changing alerting or deploy state

Before adding, removing or rerouting an alert, or concluding that something is "not muted" or "mailing":

```bash
AM='kubectl -n monitoring exec alertmanager-prometheus-kube-prometheus-alertmanager-0 -c alertmanager -- amtool --alertmanager.url=http://localhost:9093'
$AM silence query                       # active silences: these are the record for temporary mutes
$AM alert query                         # what fires, and whether it is suppressed
$AM config routes test <label=value>... # where an alert would go
kubectl -n monitoring logs alertmanager-prometheus-kube-prometheus-alertmanager-0 -c alertmanager | grep -i notify
```

A claim that an alert is or isn't being mailed rests on these, not on the routing file alone.

## S1. Muting alerts: pick by why, not by convenience

| Situation | Mechanism | Where it's recorded |
|---|---|---|
| A host or service is off on purpose for a while (trip, maintenance, hardware out) | **Alertmanager silence** | the silence's comment |
| A component is committed but not live yet (waiting on hardware, a cutover, credentials) | **Park it** (S2): no pod, so no target and no alert | a `PARKED:` comment in the manifest |
| An alert is wrong or unwanted for good | **Change in git**: drop or fix the rule, or a `null` route, with a comment saying why | the manifest comment, `docs/alerting.md`, CHANGELOG |
| Noise during a change you are making right now | A silence that ends within a few hours | the silence's comment |

Never use a git route or rule change for something temporary: it outlives the reason and nothing expires it. Never
mute by scaling a live exporter down, deleting a PrometheusRule by hand, or editing the Alertmanager config live.

**A silence** must have:
- **matchers** as narrow as the reason: the host's `job`/`instance`, never just `alertname=TargetDown`;
- **an end that matches the reason, with no cap**: the expected return date when there is one, otherwise open-ended
  (`endsAt` far out, e.g. 10 years). Projects pause for 6+ months, so a cap would only make alerts come back for
  nothing. Because an open silence never reminds anyone, its comment must say what ends it, and S0 makes every
  session read it;
- **createdBy:** `claude` for an agent, the user's name otherwise;
- **a comment** in the form `<what> <why>; ends when <condition>, expected <date or "unknown">. Set <date> by <who>.` Extending one
  appends `Extended <date> to <end>: <why>.`

Create or extend through the API, keeping the ID when extending so there's one record:

```bash
kubectl -n monitoring port-forward svc/prometheus-kube-prometheus-alertmanager 9093 &
curl -s -XPOST localhost:9093/api/v2/silences -H 'content-type: application/json' -d '{
  "id": "<existing id, to extend; omit to create>",
  "matchers": [{"name":"job","value":"ampere-.+","isRegex":true,"isEqual":true}],
  "startsAt": "<now, RFC 3339>", "endsAt": "<end, RFC 3339>",
  "createdBy": "claude", "comment": "<as above>"}'
```

Silences live on the Alertmanager PVC. Don't mirror them in git: a copy goes stale, and S0 says to read them live.
The UI to view or expire them is `http://alertmanager.monitoring.home.arpa` (or `.local`).

**A silence that ends leaves no record.** Alertmanager deletes it 120 h after its end (`--data.retention=120h`, read
from the pod 2026-12-28), and Prometheus keeps the `alertmanager_silences` count for 10 days. After that nothing
shows there ever was a mute, so mail that starts again looks like a fault. Give a silence an end date only when the
alert coming back on that date is wanted; a host that is off with no return date gets an open-ended one.
(2026-12-28: `TargetDown` for both Ampere jobs was mailing daily, with zero silences in any state and
`alertmanager_silences` at 0 for all of Prometheus's 10 days. The only trace was the 2026-11-28 CHANGELOG entry that
set their end to 2026-12-07. Replaced by two open-ended silences, `job=~ampere-.+` and `alertname=~Ampere.+`.)

## S2. Parking a component that isn't live

`replicas: 0` (or for a host scrape, leave the target out) plus a header comment that starts with the marker, so
`grep -rn 'PARKED:'` finds every parked thing:

```yaml
# PARKED: 2026-11-28. <why it can't run yet>. Enable when: <the condition>; then <the exact change, e.g. replicas: 1>.
```

`router-monitoring.yaml` is the worked example. Un-parking is a normal commit that removes the marker. Agents never
un-park on their own initiative: the condition is usually physical (a cutover, hardware), and the user decides.

## S3. State outside git

Only these may live in the cluster without being in git, and each has a documented apply path:

| State | Recorded in |
|---|---|
| Secrets | `example-secrets/` or `<service>/example_secret.yml` templates; backed up by `secrets-backup` |
| `argocd-server/` ingresses and `argocd-cm` / `argocd-rbac-cm` patches | `docs/argocd_access.md` |
| `bootstrap/apps.yaml` | `CLAUDE.md` |
| authentik group membership | the blueprint headers say so |
| Alertmanager silences | S1 |
| Postgres databases and roles created by hand | the consuming app's values comments |
| Tailscale split DNS (`home.arpa` → `192.168.0.61`), in the Tailscale admin console | `docs/lan_dns_and_vpn.md` |

Anything else done live (`kubectl scale`, `kubectl edit`, toggling auto-sync or a sync window in the Argo UI) is
drift. In the same session, either commit it or put it back. Pausing auto-sync is done in git: set
`automated.enabled: false` with a comment saying why and when it goes back on. Every field you might toggle has to
be set explicitly in git, because the root app's merge keeps live values for fields git leaves out. If an app had
auto-sync off for its first deploy, turn it back on in git once that deploy is healthy.

## S4. Holding a deploy

A hold the user asks for that has to outlive the session ("don't deploy prod until the upload finishes") goes in as a
comment next to the image tag in the values file that would be bumped:

```yaml
  # HOLD: 2026-11-28, no prod deploy until the user says the 2,500-photo upload is done.
  tag: 20261128-1520
```

Whoever bumps the tag sees the hold. Lifting it is the user's call, and the line is removed in the same commit as the
release. A hold that only lasts the session can stay in chat.

## S5. Adding a LAN service (hostname)

A LAN service is reachable as `<name>.local` (LAN, mDNS-adjacent) **and** `<name>.home.arpa` (also over Tailscale:
split DNS `home.arpa` → `192.168.0.61`; how it fits together: `docs/lan_dns_and_vpn.md`). Every new one needs all of
these:

1. **DNS:** an A record → `192.168.0.60` (Traefik LAN) in the right `.local` zone, and in the `home.arpa` zone, in
   `dns/dns.yaml`. Bump each zone's serial.
2. **Ingress:** both hosts. In a Helm chart, derive the `home.arpa` host from the `.local` one (`hasSuffix` /
   `trimSuffix`, `range` over the pair) rather than adding a second value. Copy an existing chart (photo-dump,
   gyopart).
3. **App config that names its own origin**, for both hosts: CORS origins, allowed hosts (homepage's
   `HOMEPAGE_ALLOWED_HOSTS`), OIDC redirect URIs (the authentik blueprint, plus ArgoCD's `additionalUrls`), and
   public API URLs built into a UI.
4. **Homepage:** link the `home.arpa` host (it works on the LAN and over the VPN).
5. **Verify** both hosts from this machine with `curl -sI`, expecting the same status from each. Check from the
   VPN too when you can.

Public (`*.danwils.com`) services follow `CLAUDE.md` "Public vs internal ingress" instead.

## Decisions

- 2026-11-28: no maximum silence length (user). Projects pause for 6+ months; the silence's comment and S0 replace a
  forced expiry.
