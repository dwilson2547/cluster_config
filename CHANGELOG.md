## 2026-12-31 - docs: the `noserverino` fix for Tower's share is confirmed

### Changed
- `docs/issues/2026_12_30_smb_share_root_stale_serverino.md`: status is now Fixed. Tower changed the share root's inode
  number between 2026-12-30 23:33 and 2026-12-31 14:38 UTC with both volumes mounted since the fix; neither node had a
  failed volume-stats call in the 1,245 minutes since the remount and `CSIVolumeStatsFailing` did not fire. The number
  went back to its earlier value, so it alternates; what on Tower changes it is still unverified.

## 2026-12-30 - docs: Tower's SMB share is mounted with `noserverino`

### Fixed
- `docs/issues/2026_12_30_smb_share_root_stale_serverino.md`: the share's mount root went stale on the nodes each time
  Tower changed the root's inode number (11 events and 13 `CSIVolumeStatsFailing` incidents since 2026-12-06; on
  2026-12-30 both nodes went stale 22 minutes after a restart). With `serverino`, the kernel's default, the CIFS
  client compares the number with the one it cached and answers "stale file handle". Both PVs now carry
  `noserverino`. No manifest in this repo changed: the PVs are in the gpu-scheduler and web-workflows charts. Not
  proven until Tower changes the number again without a failed volume-stats call.
- Same issue doc, "Files changed": the web-workflows half is committed in its repo as `71eded3`, under another
  session's commit message.

## 2026-12-29 - GPU time-slicing: two pods share the RTX 3080

### Added
- `gpu-operator/time-slicing.yaml` + `argocd/gpu-operator-config.yaml`: `k8s-ainode` advertises `nvidia.com/gpu: 2`
  (time-sliced, no memory isolation), so gpu-scheduler's transcode engine pod can see the card (the scheduler never
  runs a model and a transcode at once). The GPU
  operator itself is hand-installed: its ClusterPolicy is patched once to name the ConfigMap
  (`gpu-operator/README.md`, to be repeated after reinstalling the addon).

## 2026-12-28 - docs: a silence now shows on the incident-operator page

### Changed
- `docs/alerting.md`: incident-operator (`sha-03eac2564660`) reads Alertmanager's alert list once a minute, read-only.
  A silenced alert's incident is listed under "Muted in Alertmanager" instead of reading as firing; after the release
  the two Ampere `TargetDown` incidents read `muted`. No manifest in this repo changed: the setting is in the
  operator's own chart (`alertmanager.url`).

## 2026-12-28 - docs: an ended silence leaves no record; Ampere muted again, open-ended

### Changed
- `docs/operating_standard.md` S1: Alertmanager deletes a silence 120 h after its end, so a silence with an end date
  leaves nothing behind to explain why mail resumed. End dates are for when the alert coming back is wanted.
  Found because `TargetDown` for `ampere-node` and `ampere-process` was mailing daily with no silence of any state
  left (the 2026-11-28 entry below set their end to 2026-12-07). Two open-ended silences were created live
  (`job=~ampere-.+`, `alertname=~Ampere.+`, to 2036-12-28, by claude); both alerts then read `suppressed`.

## 2026-12-20 - pcv-edge-page: the lidar rig's phone page on pcv-edge.danwils.com

### Added
- `pcv-edge-page/` (1.0.3), `argocd/pcv-edge-page.yaml`: static page (nginx) that controls the capture rig over
  Bluetooth. Public without a login: Web Bluetooth needs HTTPS, the page has to open away from home, and
  it has no backend.
- `homepage-public/`: link under Tools.

## 2026-12-14 - web-workflows moved to the private container (hand-applied, private ns)

### Removed
- `argocd/web-workflows.yaml`: the project moved to the private container repo (outgrown
  web-scrapers; personal by content). Private convention: hand-applied manifests in the `private`
  namespace, never Argo. The Application was deleted live after this push (the root app has
  `prune: false`, so the file alone would not remove it).
- `example-secrets/web-workflows.yml`: the template moved into the project's `k8s/` folder.

### Changed
- `docs/postgres_backup.md`: the backed-up volume row is now `private/web-workflows-db` — the PVC
  (and its PV, hence the backup subdir) moved namespaces unchanged via PV claimRef retargeting.
- `docs/alerting.md`, `monitoring/manifests/cluster-alerts.yaml`, `docs/lan_dns_and_vpn.md`,
  `docs/operating_standard.md`: prose anonymized ("a private project"); the volume-backup entry
  and its name stay (the backup stack needs them). DNS zone `webworkflows.local` and the homepage
  entry stay: the LAN hostname is what the browser extension and homepage point at.

- `postgres/volume-backup.yaml`: comment on the web-workflows backup PV notes the namespace move (same
  PV, so the TrueNAS subdir and the backup history are unchanged).

Note for posterity: the 2026-12-05 tower-share stale-mount backtest references in the CSI alert
comment are historical; the workload now runs as `private/web-workflows-worker`.

## 2026-12-10 - vpn: ProxyPool `vpn` shares the exits out to scraper runs

### Added
- `vpn/proxypool.yml`: a scrape-job-manager `ProxyPool` (cluster-scoped; CRD from the scrape-job-manager chart
  0.7.0) listing the four NordVPN proxies and the MEGA proxy. A Scraper with `proxy: {pool: vpn}` gets one of them
  per run, at most 2 runs per proxy at once (MEGA 1), counted across dev and prod. `kubectl get proxypools` shows
  the runs on each. Nothing uses it until a Scraper opts in.

## 2026-12-10 - vpn: nordvpn-proxy becomes a pool of 4

### Changed
- `vpn/deployment.yml`: the `nordvpn-proxy` Deployment is now a StatefulSet of 4 (`sha-4c4e648f323b`). Pod N uses
  login pair N from the `nordvpn-credentials` Secret (`username-N` / `password-N`; today all four are the account's
  one service login, which every NordVPN access token resolves to, and one account allows 10 connections) and
  every 4th US city starting at its index (`CITY_SHARDS`, pod index from `apps.kubernetes.io/pod-index`), so no two
  proxies share a city or a server. Each still rotates every 20 min within its share (13-14 cities).
- New headless Service `nordvpn-proxy`: each proxy is `nordvpn-proxy-N.nordvpn-proxy.vpn.svc.cluster.local:8118`.
  Clients pin one; nothing load-balances across them (Cloudflare's clearance cookie is tied to the exit IP).
- `nordvpn-proxy-entrypoint` (and NodePort 30008) now selects pod 0 only, so its existing clients (prod
  parts-direct, rockauto dev) keep one exit and need no change.
- `example-secrets/vpn/secret.yml`: template for `nordvpn-credentials` (replaces `vpn-creds`, no longer used).
- Scaling: add a pair to the Secret, then raise `replicas` and `CITY_SHARDS` together.

## 2026-12-10 - vpn: nordvpn-proxy rotates across US cities

### Changed
- `vpn/deployment.yml`: `nordvpn-proxy` image pinned to `dwilson2547/nordvpn-proxy:sha-096ff132c9ee` (was `latest`),
  with `COUNTRY=us` and `CITIES=all`. Each 20-minute rotation now goes to a random US city (never the one it is
  leaving) and a random server there under the load limit. Before, it took NordVPN's recommendations, the servers
  nearest the cluster: all in one city and 3 subnets, so every exit for days came from the same few address
  blocks. NordVPN lists 2,302 US OpenVPN-TCP servers in 55 cities. A test Job on this image rotated through
  4 cities in 4 subnets with 36/36 proxied requests answered.

## 2026-12-10 - vpn: megavpn-proxy, a second scraper egress over MEGA VPN

### Added
- `vpn/megavpn-proxy.yml`: Privoxy on 8118 over a WireGuard tunnel to MEGA VPN, image
  `ghcr.io/dwilson2547/megavpn-proxy:sha-1e24cd6312b6` (source `tools/megavpn-proxy`). It moves to another of
  the 10 US MEGA servers every 20 min, and away from a server that stops answering within about a minute.
  Clients: `megavpn-proxy-entrypoint.vpn.svc.cluster.local:8118`, or NodePort 30009 from the LAN. `Recreate`
  strategy, so two pods never run the same WireGuard identity at once.
- `example-secrets/vpn/megavpn-proxy.yml`: the two hand-made objects it needs, `megavpn-wireguard` (MEGA's
  config file as `wg0.conf`) and `ghcr-pull` (registry login).

## 2026-12-08 - postgres: pgvector sized to keep photo_dump in memory

### Changed
- `postgres/postgres.yaml`: `postgres-pgvector` memory limit 2Gi -> 8Gi (request 1Gi -> 4Gi); Postgres args
  `shared_buffers=2GB`, `effective_cache_size=6GB`, `work_mem=16MB`, `maintenance_work_mem=512MB`; `/dev/shm`
  512Mi -> 1Gi so a parallel HNSW build's segment (about `maintenance_work_mem`) still fits. photo_dump had grown
  to 3.3 GB (127k photos, 196k faces) and the 2Gi container sat at its limit with stock settings (128MB
  `shared_buffers`), re-reading pages from NFS; confirming a face in photo-dump took ~20 s. Live 2026-12-08
  00:50 UTC (`4bfe6f7`). The photo-dump face-match query went 1.28 s -> 0.88 s warm, all from shared buffers.
- `postgres-pgvector` must not run on a GPU node: required node affinity `nvidia.com/gpu.present NotIn ["true"]`
  (the GPU operator's label). The memory rollout above had rescheduled it onto `daniel-ainode1`, which loads
  models off the same NFS export and is memory-overcommitted.

## 2026-12-01 - authentik: photo-dump dev sign-in from home.arpa

### Fixed
- `authentik/blueprints/photo-dump.yaml`: dev's `photo-dump-dev.home.arpa` callback and logout URIs, next to the
  `.local` ones. Signing in from home.arpa came back to `.local` and failed ("State not equal in request and
  response"); the app now sends the callback on the host the sign-in started from (photo-dump `OIDC_ALT_HOSTS`).

## 2026-12-01 - postgres: restore tests pass again; pgvector gets a real /dev/shm

### Fixed
- Both weekly restore tests failed on 2026-11-29; the nightly dumps were fine. Write-up:
  `docs/issues/2026_12_01_restore_test_shm_and_stale_dir.md`.
- `postgres/postgres.yaml`: `postgres-pgvector` and `postgres-pgvector-dev` mount a memory-backed `/dev/shm`
  (512Mi). The 64M default failed the parallel HNSW index build in `slashdot_news`'s restore, and would have
  failed a real restore the same way.
- `postgres/backup.yaml`: `restore-test.sh` tests the databases on the server instead of the directories on
  the share. `list-databases.sql` in the scripts ConfigMap is the one list both scripts read. A renamed
  database's leftover directory (v17 `photo_dump`, renamed 2026-10-25) is now `skipped`, not a failure.

## 2026-11-29 - docs: LAN names and VPN access; router monitoring; pointers

### Added
- `docs/lan_dns_and_vpn.md`: `.local` and `home.arpa`, coredns-local, Tailscale subnet routing, and split DNS (kept
  in the Tailscale admin console, not git). Also the Helm twin-host pattern, and which settings must name both
  hosts.
- `docs/alerting.md`: a Router (RB5009) section (mktxp, its two alerts, parked until cutover). The Ampere section
  says how it's muted while off and where to check (live silences), without copying them.

### Changed
- `docs/operating_standard.md`: Tailscale split DNS added to S3's list of state outside git; S5 links the new doc.
- `CLAUDE.md`: Key Ingress Hostnames notes the `.home.arpa` twin of every `.local` host.

## 2026-11-29 - offsite-backup: monthly restore test of the bucket copy; Syncthing mirror dropped

### Added
- `offsite-backup/restore-test.yaml`: CronJob `offsite-restore-test`, on the 8th of each month at noon ET, for
  photo-dump-prod, nodewright and photo-dump-dev. It compares the listings of each bucket and its encrypted MEGA copy,
  so every object older than 3 days must be there at the same size. It then downloads 50 random objects, decrypts
  them and compares them byte for byte with the originals. part-images is left out: ~6.9M objects, scraped data.
- Alert `OffsiteBackupRestoreTestStale`: no pass in 40 days. Failed runs alert as `OffsiteBackupJobFailed`.

### Changed
- `docs/offsite_backup.md`: the restore test, and a correction. The doc said Syncthing mirrors the backup share;
  that was only ever planned, and is now dropped (user).

## 2026-11-28 - web-workflows auto-sync on; rtk2go-relay parked; silences have no maximum length

### Changed
- `argocd/web-workflows.yaml`: `automated.enabled: true`, set explicitly. Auto-sync had been off live since its first
  deploy, and git didn't set the field, so the root app kept the live `false`. Before the change the app was Synced at
  `main` HEAD (`106c06b`) with no resource out of sync, so turning auto-sync on deploys nothing new.
- `rtk-caster/deployment.yml`: `rtk2go-relay` has a `PARKED:` line. The base station firmware was never flashed, and
  `rtk-caster-secret` has no `rtk2go_*` keys.
- `docs/operating_standard.md`: the 14-day silence cap is dropped (the user's decision; projects pause for 6+ months).
  A silence ends with its reason, or is open-ended, and its comment says what ends it. S3 now says to set any field you
  might toggle explicitly in git.

## 2026-11-28 - docs: operating standard for muting, parking, out-of-git state, holds and LAN hostnames

### Added
- `docs/operating_standard.md`: what went wrong (the Ampere mute added on top of existing silences, an unexplained
  `replicas: 0`, auto-sync turned off live with no record, a deploy hold kept only in chat) and the rules that follow
  from it. Check live silences first (S0). Temporary mutes are silences with a set comment form (the 14-day cap was later dropped)
  (S1). Parked components get a `PARKED:` line (S2). A fixed list of what may live outside git (S3). Deploy holds go
  next to the image tag as `HOLD:` (S4). A checklist for new LAN hostnames on `.local` plus `.home.arpa` (S5).
- `CLAUDE.md` points to it. The "all apps auto-sync" claim is corrected (timescaledb syncs manually), as is
  "photo-dump-dev (0 replicas)" (it runs 1 of each).
- mktxp (`router-monitoring.yaml`) carries the `PARKED:` marker.

### Open
- web-workflows auto-sync is off live but on in git; `rtk2go-relay` is at 0 replicas with no reason recorded.

## 2026-11-28 - monitoring: Ampere mute route reverted; the box is covered by Alertmanager silences

### Removed
- The `ampere-node|ampere-process` -> `null` route added earlier today. Its note was wrong: the Ampere alerts were
  not mailing, they were already silenced (two Alertmanager silences, `job=~ampere-.+` and `alertname=~Ampere.+`).
  Ampere may come back any day, and a route in git would keep muting it after that. The silences were extended to
  2026-12-07 instead; if the box is still off then, the emails resume as a reminder.

## 2026-11-28 - homepage links on home.arpa; router metrics parked at 0 replicas

### Changed
- `homepage`: all 30 service links and the search box now use `home.arpa`, so the dashboard works over Tailscale.
  At home they resolve from the same CoreDNS that serves `.local`.
- `monitoring/manifests/router-monitoring.yaml`: mktxp at `replicas: 0` until the router cutover. The router is
  still bench-only and unreachable, so the pod crash-looped. With no pod there is no scrape target, so neither
  TargetDown nor a crash-loop alert fires, and the router rules have no metrics. Set `replicas: 1` after cutover.

## 2026-11-28 - LAN services also answer on home.arpa (reachable over Tailscale)

### Added
- Every LAN ingress here also serves the `home.arpa` twin of its `.local` host: `argocd.home.arpa`,
  `home.cluster.home.arpa`, `alertmanager.monitoring.home.arpa`, `prometheus.monitoring.home.arpa`,
  `iggy.pub-sub.home.arpa`, `iggy-web.pub-sub.home.arpa`, `search.home.arpa`. `.local` stays.
  Why: `.local` is mDNS-only (RFC 6762), so Tailscale clients and phones never send it to a DNS server, and the
  LAN services were unreachable over the VPN. The Tailscale admin console now splits `home.arpa` to
  192.168.0.61 (verified from a remote tailnet laptop). The project charts got the same change in their own repos
  (gyopart, scrape_stack, photo_dump dev, drone-build-sim, robo-services, web-workflows).
- `dns/dns.yaml`: `search.home.arpa`. searxng's `search.local` never had a zone, so it never resolved.
- ArgoCD: `http://argocd.home.arpa` in `additionalUrls` (argocd-cm-patch, applied by hand) and as an authentik
  redirect URI, so SSO works on the new host (blueprint applied at once with `ak apply_blueprint`; verified the
  authorize step now reaches the sign-in flow). The ingress (`argocd-server/ingress.yaml`) is applied by hand too.

### Changed
- `pub-sub`: the Iggy web UI's `PUBLIC_IGGY_API_URL` (sent to the browser, which calls the API directly) is now
  `http://iggy.pub-sub.home.arpa`, and the API allows both web UI origins. home.arpa resolves wherever .local does
  (same CoreDNS) and also over Tailscale. The API already answers CORS with `*` (checked from both origins), so
  the added origin only matters if that's ever tightened.
- `homepage`: `HOMEPAGE_ALLOWED_HOSTS` includes `home.cluster.home.arpa`. Its links still point at `.local`.

## 2026-11-20 - tailscale: subnet router for remote access

### Added
- `tailscale/`, `argocd/tailscale.yaml`: a Tailscale node (`home-k8s`, userspace networking) advertising the LAN
  `192.168.0.0/24` and offering itself as an exit node, for reaching home services while away. Node state is kept in
  the `tailscale-state` Secret, so the auth key (`example-secrets/tailscale/secret.yml`) is only needed for first login.

## 2026-11-15 - monitoring: Ampere data volumes in the filesystem metrics

### Added
- `monitoring/hosts/ampere/prometheus-node-exporter.default`: node_exporter settings for the box, so `/mnt/data1` and
  `/mnt/data2` show in "Free space by volume" (Ubuntu's build skips everything under `/mnt`).

## 2026-11-10 - monitoring: Ampere Altra host and process metrics

### Added
- `monitoring/manifests/ampere-monitoring.yaml`: scrape jobs `ampere-node` (node_exporter) and `ampere-process`
  (process-exporter) for the Altra at 192.168.0.13, so it is visible whether the box is idle and, if not, what runs.
- `monitoring/manifests/ampere-dashboard.yaml` (generator `monitoring/dashboards/gen_ampere_node.py`): idle/busy
  state in cores, a table of live processes by CPU and RAM, and top-10 CPU and RAM history.
- `monitoring/hosts/ampere/process-exporter.yml`: the process grouping installed on the box.

## 2026-11-07 - ai-services removed

### Removed
- `ai-services/`, `argocd/ai-services.yaml`: the abandoned agent knowledge services (ai-notes, ai-playbooks,
  ai-tool-docs, context-store, todo-store), replaced by repo-local markdown in the workspace. Also their
  `ai-services.local` zone and `*.ai-services` records in `dns/dns.yaml`, and their homepage links. Their four
  volumes were set to Retain first, so the data stays on the NFS share (`nfs_dataset`, directories named after the
  PVs) until deleted by hand.

## 2026-11-05 - monitoring: Tower CPU alerts no longer skip the parity check

### Changed
- `monitoring/manifests/tower-monitoring.yaml`: removed the parity window from `TowerCPUSaturated` and
  `TowerCPUElevated`. The 2026-11-01 check ran about 16h, not the 22h recorded on 2026-10-20, and host CPU peaked at 38%
  on the 5m average and 19% on the 15m average, under both thresholds.

## 2026-11-01 - gen-ai-platform at genai.danwils.com

### Added
- `argocd/gen-ai-platform.yaml`: gen-ai-platform (chart `helm/gen-ai-platform` in `dwilson2547/gen-ai-platform`,
  `main`) into namespace `gen-ai-platform`; image `dwilson2547/gen-ai-platform:0.1.0`. Public on pubsecure
  (letsencrypt-prod, external-dns), but only a splash page without a session.
- `authentik/blueprints/gen-ai-platform.yaml` (+ kustomization, `AUTHENTIK_GEN_AI_PLATFORM_CLIENT_SECRET` in
  `authentik/values.yaml`, optional until the Secret exists): confidential OIDC client `gen-ai-platform`, code flow,
  per-provider issuer; the application is bound to group `gen-ai-platform-users` (membership by hand), so only members
  can sign in.
- `postgres/init-gen-ai-platform.sql`: role and database `gen_ai_platform` on the plain postgres. Run by
  `ai/gen-ai-platform/scripts/create-secrets.sh`, which also makes the namespace's Secrets (database URL, a
  gpu-scheduler client token, AIStor bucket keys, the OIDC client secret in both namespaces).
- Homepage link "genai" (Tools).

## 2026-10-26 - homepage: gpu-scheduler dashboard

### Added
- Homepage link "GPU Scheduler" (AI Services) to `http://gpu-scheduler.cluster.local`, the gpu-scheduler chart's
  read-only dashboard. LAN only: its Ingress is on the internal Traefik, and the `cluster.local` wildcard already
  resolves it, so no DNS change.

## 2026-10-25 - monitoring: GPU metrics from the DCGM exporter

### Added
- ServiceMonitor `nvidia-dcgm-exporter` (in `monitoring/manifests/service-monitor.yaml`) so Prometheus scrapes the
  DCGM exporter that the hand-installed NVIDIA GPU operator runs on the GPU node (`gpu-operator-resources`, port
  `gpu-metrics`/9400). `honorLabels` keeps the exporter's `pod`/`namespace` labels, which name the workload holding
  the GPU.
- Grafana dashboard "NVIDIA DCGM Exporter Dashboard" (`monitoring/manifests/gpu-dashboard.yaml`, uid `nvidia-dcgm`),
  imported from grafana.com 12239. Its Tensor Core panel is replaced with memory-copy utilization because the
  exporter publishes no `DCGM_FI_PROF_*` metrics for the RTX 3080 (checked against its `/metrics`).

## 2026-10-25 - postgres: photo-dump moved to the pgvector instances

### Changed
- photo-dump's database moved to `postgres-pgvector` (prod) and `postgres-pgvector-dev` (dev), so its upcoming photo
  embeddings live in the app's one database. Moved with `postgres/migrate-db-to-pgvector.sh`, and exact row counts
  matched (prod: 587 images, 2248 tag links). `dburl` in `postgres-photo-dump-creds` / `postgres-photo-dump-dev-creds`
  was repointed. Verified that the prod API holds its connection on postgres-pgvector, has none on postgres, and
  serves `/api/tags/get` (34 tags). The sources are parked as `photo_dump_moved_20261025` on `postgres-0` /
  `postgres-dev-0` for rollback. Drop them after 2026-11-01.

## 2026-10-25 - postgres: script to move an app database onto a pgvector instance

### Added
- `postgres/migrate-db-to-pgvector.sh`: moves one database from a plain v17 instance to a pgvector v16 instance. It
  copies the owner role with its SCRAM hash, creates the database with the `vector` extension, and does a plain-SQL
  dump and restore, dropping the v17-only `SET transaction_timeout` line. It stops before switching the app if exact
  row counts differ. If they match, it repoints the app Secret's host, restarts the app, and renames the source
  database to `<db>_moved_<date>` so it's kept for rollback. Rehearsed with photo-dump's dev database into a local
  pgvector pg16: every row count matched, and ownership, sequences and the password hash all carried over.

## 2026-10-25 - gpu-scheduler: shared GPU model scheduler on k8s-ainode

### Added
- `argocd/gpu-scheduler.yaml`: deploys `dwilson2547/gpu-scheduler` (`helm/gpu-scheduler`, `values-prod.yaml`) to
  namespace `gpu-scheduler`. Services queue work for a model, and one GPU loop pinned to `daniel-ainode1`
  (`nvidia.com/gpu: 1`) loads models and works through the queues. Each model has its own `nfs-dataset` PVC
  (`gpu-scheduler-model-<name>`). The first model is `siglip2` (image and text embeddings). The API is in-cluster only
  (`gpu-scheduler-api.gpu-scheduler.svc`), with no Ingress.
- `postgres/init-gpu-scheduler.sql`: role and database `gpu_scheduler` on the prod postgres. Hand-applied Secrets in
  `gpu-scheduler`: `gpu-scheduler-db` (`DATABASE_URL`) and `gpu-scheduler-tokens` (`GPU_SCHEDULER_TOKENS`).

## 2026-10-21 - public edge: TLS 1.2 minimum and HSTS at Cloudflare

### Changed
- Cloudflare (dashboard): minimum TLS raised to 1.2, HSTS on (1 month, includeSubDomains, no preload), No-Sniff on.
  Cloudflare's security insights flagged legacy TLS and missing HSTS. Settings and checks recorded in
  `docs/public_edge_protection.md` → "Cloudflare TLS and HSTS".

## 2026-10-20 - monitoring: catch a throttled, churning miner on Tower

### Added
- `TowerContainerCPUSustained`: a container's 1h average CPU above 1 core, held for 2h. The real miner used 1–2 cores
  as short-lived processes hopping between cores, which slipped under every other CPU threshold. See
  `docs/alerting.md` → "Tower (Unraid)".

## 2026-10-20 - monitoring: per-container CPU on Tower via cAdvisor

### Added
- `monitoring/manifests/tower-monitoring.yaml`: `ScrapeConfig` `tower-cadvisor` (Tower's cAdvisor on :8080, filtered
  to CPU/memory/network, with `container_label_*` dropped), and alert `TowerContainerCPUHigh`, which fires when one
  container uses more than 6 of 12 cores for 30m and names it.

## 2026-10-20 - monitoring: Tower CPU alerts skip the monthly parity check

### Changed
- `monitoring/manifests/tower-monitoring.yaml`: `TowerCPUSaturated` and `TowerCPUElevated` are suppressed from
  00:00 UTC on the 1st to 12:00 UTC on the 2nd. The monthly parity check pins every core for about 22h from local
  midnight on the 1st.

## 2026-10-20 - monitoring: scrape Tower and alert on compromise signals

### Added
- `monitoring/manifests/tower-monitoring.yaml`: a `ScrapeConfig` for Tower's node_exporter (job `tower-node`), and
  `tower-alerts` with four alerts: connection-table flood, sustained CPU saturation, long elevated CPU (not mailed),
  and btrfs device errors. These target the signals of the 2026-10 Plex compromise, a miner plus a residential
  proxy, neither of which showed up as router bandwidth. See `docs/alerting.md` → "Tower (Unraid)".

## 2026-10-18 - postgres backups: Unraid NFS wedge root-caused and fixed

### Fixed
- Backup share wedging k8s NFS clients until reboot: Tower's nfsd (kernel 6.1.82) deadlocked its NFSv4.1
  callback workqueue (upstream 961b4b5e86bf / CVE-2025-21795). Tower is now on Unraid 7.x (kernel 6.18.54), with
  delegations disabled. See [docs/issues/2026_10_18_unraid_nfs_v41_client_wedge.md](docs/issues/2026_10_18_unraid_nfs_v41_client_wedge.md)
- `postgres/backup.yaml`: the restore test fails on unreadable or empty backup directories instead of silently
  skipping them and reporting success

### Added
- `docs/postgres_backup.md`: "When the backup share hangs" runbook and two new gotchas

## 2026-10-18 - dns: add consolidated home.arpa zone (RFC 8375), first step off .local

### Added

- `dns/dns.yaml`: new `home.arpa` zone, consolidating every per-service `.local`
  zone as subdomains (`scrapestack.home.arpa`, `api.scrapestack.home.arpa`,
  `argocd.home.arpa`, `home.cluster.home.arpa`, ...). Records mirror the `.local`
  zones exactly. Both namespaces are served during the transition; the `.local`
  zones are removed once references are migrated. Motivation: `.local` is
  RFC 6762-reserved for mDNS, so systemd-resolved hosts (the vmk8 VMs) refuse to
  resolve it via unicast DNS; `home.arpa` is the RFC 8375 domain intended for
  exactly this. Also removes the shadowing between the external `cluster.local`
  zone and the in-cluster Kubernetes domain of the same name.

## 2026-10-15 - docs: postgres backup runbook

### Added
- `docs/postgres_backup.md`: consolidated design + restore runbook for the automated
  backups (schedules, layout on the NAS, restore procedure, version-matching rule,
  alerting, gotchas).

## 2026-10-15 - monitoring: expose Alertmanager UI on the LAN

### Added
- LAN ingress for Alertmanager at http://alertmanager.monitoring.local (monitoring/manifests/
  ingress.yaml, traefik class; the existing monitoring.local wildcard in dns.yaml already
  resolves the host to 192.168.0.60). Homepage "Cluster" group gains an Alertmanager entry.

## 2026-10-15 - monitoring: fix false-positive PostgresBackupStale alerts

### Fixed
- The `unless` clause in the backup staleness alerts matched on the full label set:
  `kube_cronjob_info` carries labels (`schedule`, `timezone`, ...) that
  `kube_cronjob_status_last_successful_time` lacks, so the "never succeeded" branch fired
  even when a success was 4 hours old. Now matches `unless on(namespace, cronjob)`.
  Caught during end-to-end verification: the false positive emailed, which is also proof
  the alert-to-email path works (2 emails dispatched, per
  `alertmanager_notifications_total{integration="email"}`).

## 2026-10-15 - monitoring: email alerts for postgres backup failures

### Added
- `monitoring/manifests/postgres-backup-alerts.yaml`: PrometheusRule (4 alerts on the
  backup CronJobs) + an AlertmanagerConfig routing them to dwilson2547@gmail.com over
  Gmail SMTP (secret `alertmanager-smtp` in namespace postgres, copied by hand from
  `scrape-job-manager-smtp` - same channel as authentik and scrape-job-manager).
  Alerts: PostgresBackupJobFailed (failed job), PostgresBackupStale (no successful run
  in 26h - catches suspended/silent CronJobs), PostgresRestoreTestStale (weekly restore
  test not succeeded in 8 days), PostgresBackupSuspended (suspend flag).
  The AlertmanagerConfig sits in namespace postgres because the operator routes configs
  by their namespace and the job metrics carry namespace=postgres.
- `prometheus-values.yaml`: alertmanagerSpec now selects AlertmanagerConfig CRs from any
  namespace (alertmanagerConfigSelector/alertmanagerConfigNamespaceSelector).

## 2026-10-15 - postgres backup: drop the private namespace from backup scope

### Removed
- The private-namespace backup objects (PV `postgres-backup-nfs-private`, PVC/ConfigMap
  `postgres-backup`, CronJobs `postgres-backup` + `postgres-restore-test` in `private`):
  per user decision the reddit_archive postgres is not backed up. The live objects were
  deleted by hand (the postgres app does not prune). Existing dumps under
  `/backups/private-postgres/` on 192.168.0.15 were left in place.

## 2026-10-15 - postgres backup: version-matched clients for the pgvector instance

### Fixed
- First end-to-end verification caught the pgvector restore test failing with
  `unrecognized configuration parameter "transaction_timeout"`: the v17 `pg_restore` emits a
  v17-only GUC that the PG16 pgvector server rejects. Backup/restore CronJobs are now split
  per instance with matching client images (`postgres:17` / `pgvector/pgvector:pg16`) and a
  single generic script — see
  [docs/issues/2026_10_15_pgvector_restore_transaction_timeout.md](docs/issues/2026_10_15_pgvector_restore_transaction_timeout.md).
  First manual runs verified: all 15 databases on `postgres` (incl. 23GB parts_interchange)
  dumped and restored, reddit_archive dumped and restored on the NAS.

## 2026-10-15 - postgres: automated nightly backups to the Unraid NAS

### Added
- `postgres/backup.yaml`: nightly logical backups for the prod postgres instances
  (`postgres` and `postgres-pgvector` in namespace `postgres`; `postgres` in `private`, i.e.
  reddit_archive). Dumps (`pg_dump -Fc`, plus `pg_dumpall --globals-only`) land on
  192.168.0.15:/mnt/user/cluster_backup — a separate box from the live data on 192.168.0.10 —
  via two static NFS PVs (`nfs-backup` storage class, `Retain`). The export squashes to
  uid 99 / gid 100, so the pods run as 99:100. Retention: 7 daily + 4 Sunday-weekly per database.
- Weekly restore-test CronJobs (Sunday 05:00-06:00 ET) that restore the newest dump of every
  database into a `_restore_test_` scratch DB, verify nonzero user tables, and drop it.
- Backup CronJobs run at 02:30-02:45 ET with `timeZone: America/New_York`.

### Changed
- `argocd/postgres.yaml`: added `automated: selfHeal` sync (no prune) so pushes to `postgres/`
  deploy without a manual sync, matching the other core apps.

## 2026-10-15 - rockauto: dev test deployment of the rockauto_revival crawler

### Added
- `rockauto/dev/` (namespace, ScrapePool `rockauto-catalog`, Scraper + ScrapeJob `revival`) and
  `argocd/rockauto-dev.yaml`: first deployment of the RockAuto catalogue crawler under
  scrape-job-manager. Dev scope is bounded by `ROCKAUTO_SEED_MAKES=honda,ford,toyota`; the
  webcache bucket `rockauto_revival` is bounded by a retention config on the cache service.
- `postgres/init-rockauto.sql` for the shared `rockauto` database (credentials secret applied
  manually, template in `example-secrets/rockauto/secret.yml`).

## 2026-10-15 - Remove canvas-viewer; drop sjm.local; public homepage sections

### Removed
- canvas-viewer (`argocd/canvas-viewer.yaml`, `canvas-viewer/`, its `canvas-viewer.local` DNS zone
  and both homepage entries). nodewright has PNG export, so the viewer was redundant and only added
  a public endpoint (`canvas-viewer.danwils.com`). The root app has `prune: false`, so the
  Application and its namespace were deleted by hand.
- `sjm.local` DNS zone: the scrape-job-manager UI moved to `https://sjm.danwils.com` behind
  authentik (blueprint `authentik/blueprints/scrape-job-manager.yaml`, group `sjm-admins`).

### Changed
- homepage-public: services split into Applications / Tools / Infrastructure rows; added gyopart
  and Scrape Job Manager; ArgoCD icon name fixed (`argo-cd`).

## 2026-10-15 - smb-csi: fix kubelet dir for snap-confined microk8s

### Fixed
- The csi-driver-smb chart defaults its node hostPaths to `/var/lib/kubelet`,
  but this cluster's kubelet (snap-confined microk8s) lives at
  `/var/snap/microk8s/common/var/lib/kubelet` — the csi-nfs-node daemonset already
  used the snap path. Symptom: NodePublishVolume reported success yet the kubelet
  failed every worker container with `stat .../kubernetes.io~csi/tower-share/mount:
  no such file or directory`. The smb-csi app now sets `node.kubelet` to the snap
  path, matching NFS. (Also in this day's earlier commits: web-workflows plex scan
  made optional.)

## 2026-10-15 - web-workflows: plex scan optional

### Changed
- `web-workflows/values.yaml` (in the web-workflows submodule): the Plex section
  refresh is now gated behind `plex.enabled: false` by default — the token could
  not be retrieved, so the library is refreshed manually in Plex. The worker
  no longer references the `web-workflows-plex` secret (which would have blocked
  the pod from starting); the scan code path remains a no-op without the env
  vars and can be re-enabled later.

## 2026-10-14 - web-workflows deployed; smb-csi driver added

### Added
- `web-workflows` (browser workflow automation — MV3 extension sensor + backend
  state/queue + download worker): new helm-based app, chart at
  `web-scrapers/web-workflows/helm/web-workflows`, ArgoCD app
  `argocd/web-workflows.yaml`. Ingress at `webworkflows.local` (DNS zone +
  Corefile block added), homepage entry added. SQLite DB on a small nfs-dataset
  PVC with `WW_DB_JOURNAL=delete` (WAL is unsafe on network storage); episode
  downloads land on the tower unraid share `\\TOWER\Share\Anime` via a static
  SMB CSI PV (`tower-share`, storageClassName `tower-smb`) with the worker
  mounting subPath `Anime`.
- `argocd/smb-csi.yaml`: installs csi-driver-smb 1.20.3 from the upstream helm
  repo into kube-system — the cluster previously only had NFS CSI.
- `example-secrets/web-workflows.yml`: templates for the two manual secrets:
  `tower-share-creds` (SMB mount username/password, referenced by the PV's
  `nodeStageSecretRef` — credentials never appear in any path or values file)
  and `web-workflows-plex` (`WW_PLEX_URL`/`WW_PLEX_TOKEN`). Both must be
  applied by hand before the worker can stage the share or trigger scans.

## 2026-10-13 - motorcycles: ducati duplicate-part fix

### Fixed
- The ducati prod run died on `diagram_part_pkey`: a table can list one part at
  several callouts, and with `autoflush=False` a DB-only existence check can't
  see a page's own pending inserts — both flush at commit and collide. Part rows
  now collapse by code before inserting (first callout is ref_num, all callouts
  land in extras["ref_nums"], same shape as aprilia). Also fixed a cosmetic
  variable shadowing that printed part codes as drawing codes in the log.

## 2026-10-13 - motorcycles: ducati verified in prod; operator cap + suzuki race

### Changed
- `motorcycles/prod/ducati.yaml`: ducati live in prod (timeout 8h, same digest);
  dev job suspended and timeout restored to 8h. Dev verified (84 tables,
  1,150 parts in 5m). Two image fixes after the first dev run: lxml was missing
  from requirements, and the motorcycle↔diagram link was never written
  (backfilled 74 rows in the DB via SQL).
- The scrape-job-manager looked "stalled" but was at its maxConcurrentRuns=6
  cap: queued run-now requests (including a forgotten suzuki dev run) waited
  hours and then dispatched concurrently with prod, racing on diagram inserts.
  maxConcurrentRuns bumped to 10 (scrape-job-manager repo, values-prod.yaml),
  suzuki's diagram insert is now race-safe (IntegrityError → adopt existing
  row), and suzuki prod was re-run with the fixed image.

## 2026-10-13 - motorcycles: ducati scraper

### Added
- `motorcycles/dev/ducati.yaml`: ducati Scraper + ScrapeJob (image
  `dwilson2547/motorcycle-scraper-ducati` pinned by digest). Browser-free SVG
  path: Ducati Omaha's Issuu catalogues render per-page SVGs whose text layer
  covers both born-digital catalogues and scans (Issuu's own OCR) — no PDF
  downloads, no local OCR. Timeout 5m for the initial verification run —
  restore to 8h once checked.

## 2026-10-13 - motorcycles: prod verified, dev jobs suspended

### Changed
- Dev ScrapeJobs for harley/yamaha/suzuki `suspend: true` — prod owns the
  schedule (run-now in dev only for testing). Prod backfill runs dispatched
  2026-10-13 06:37Z and scraping cleanly (harley ~1 req/s on the ARI API,
  yamaha hitting real diagram data, suzuki riding out the intermittent
  Cloudflare challenge).

## 2026-10-13 - motorcycles: harley, yamaha, suzuki in prod

### Added
- `motorcycles/prod/{harley,yamaha,suzuki}.yaml`: the three scrapers live in prod
  (timeout 8h, same digests as dev). Dev verified 2026-10-13: harley 177 diagrams /
  2 motorcycles in 5m; yamaha enumeration + sparse-data skips (44 diagrams first pass);
  suzuki stealth-browser challenge recovery (2 diagrams in 5m — the Cloudflare
  challenge is intermittent; stuck pages are skipped, 5 consecutive abort a run).
  Dev timeouts restored to 8h.

## 2026-10-13 - motorcycles: suzuki scraper

### Added
- `motorcycles/dev/suzuki.yaml`: suzuki Scraper + ScrapeJob (image
  `dwilson2547/motorcycle-scraper-suzuki` pinned by digest; ships Chromium +
  playwright-stealth because suzukipartshouse.com sits behind a Cloudflare
  managed challenge; 512Mi/1Gi memory for the browser). request-auth paces
  `www.suzukipartshouse.com` at 1 req/30s in both namespaces (request-auth DB).
  Timeout 5m for the initial verification run — restore to 8h once checked.

## 2026-10-13 - motorcycles: harley + yamaha scrapers

### Added
- `motorcycles/dev/harley.yaml`: harley Scraper + ScrapeJob (image
  `dwilson2547/motorcycle-scraper-harley` pinned by digest). Browser-free: the
  ARI PartStream API that powers the harley-davidson.com parts widget moved
  under the `/Parts/` path prefix (old bare paths now return an empty 200).
  Timeout 5m for the initial verification run — restore to 8h once checked.
- `motorcycles/dev/yamaha.yaml`: yamaha Scraper + ScrapeJob (image
  `dwilson2547/motorcycle-scraper-yamaha` pinned by digest). Browser-free since
  the 2026 redesign: anonymous `POST api.yamaha-motor.com/auth` token + legacy
  browse API + Next.js `_next/data` JSONs (the old POC API host now resolves to
  private IPs). Timeout 5m for verification.

## 2026-10-13 - motorcycles: harley scraper

### Added
- `motorcycles/dev/harley.yaml`: harley Scraper + ScrapeJob (image
  `dwilson2547/motorcycle-scraper-harley` pinned by digest). Browser-free: the
  ARI PartStream API that powers the harley-davidson.com parts widget moved
  under the `/Parts/` path prefix (old bare paths now return an empty 200).
  Timeout 5m for the initial verification run — restore to 8h once checked.

## 2026-10-13 - motorcycles: aprilia verified in prod

### Changed
- `motorcycles/prod/aprilia.yaml`: timeout back to 8h after the verification runs (prod run
  20261013041952 with challenge detection: 9 diagrams, Healthy). `motorcycles/dev/aprilia.yaml`:
  ScrapeJob `suspend: true` — prod owns the schedule now, dev run-now only for testing.

## 2026-10-12 - motorcycles: aprilia scraper

### Added
- `motorcycles/dev/aprilia.yaml`, `motorcycles/prod/aprilia.yaml`: aprilia Scraper + ScrapeJob
  (image `dwilson2547/motorcycle-scraper-aprilia` pinned by digest, timeout 8h). Writes to the
  shared `motorcycle_parts` DB like kawasaki; the site is server-rendered since its redesign, so
  no browser is needed. Dev verified 2026-10-13 (run 20261013035511: 94 diagrams in 5m).

### Fixed
- The aprilia catalogue throttles per IP (~400 requests per ~15 min) and serves a reCAPTCHA
  "Verification Required" page instead of an HTTP error; the first prod run (20261013040255)
  tripped it mid-run and recorded 28 empty diagrams. Image rebuilt with challenge-page
  detection (never cached, aborts the run gracefully); the poisoned webcache entries were
  purged and the DB rows cleaned. request-auth now paces
  `aprilia.genuine-parts-catalogue.com` at 1 req/15s (set via the request-auth API in both
  scrape-stack namespaces — the rate lives in the request-auth DB, not in git).

## 2026-10-12 - motorcycles scrape fleet (kawasaki)

### Added
- `motorcycles/dev/`, `motorcycles/prod/`: namespaces `motorcycles-dev` / `motorcycles` with a
  `motorcycle-parts` ScrapePool (weekly, Mon–Fri 09:00–19:00 America/New_York) and the kawasaki
  Scraper/ScrapeJob (image `dwilson2547/motorcycle-scraper-kawasaki` pinned by digest, timeout 8h,
  `health: {minItems: 0, maxDropPct: 100}` — a completed reference catalogue legitimately yields
  zero new items). Prod job starts suspended until the dev run is verified.
- `argocd/motorcycles-dev.yaml`, `argocd/motorcycles.yaml`: the two apps (this repo, `main`).
- `postgres/init-motorcycle-parts.sql`: role + database `motorcycle_parts` on the prod postgres for
  the shared motorcycle parts reference DB (scraper code: `automotive/motorcycles/` in the workspace
  repo; release status tracked in `automotive/motorcycles/RELEASES.md` there).
- `example-secrets/motorcycles/secret.yml`: template for `motorcycle-parts-credentials`
  (MOTORCYCLE_USER / MOTORCYCLE_PASSWORD), applied by hand to both namespaces.

## 2026-10-12 - scrape-job-manager UI at sjm.local

### Added
- `dns/dns.yaml`: CoreDNS zone `sjm.local` (apex → 192.168.0.60, Traefik) for the scrape-job-manager
  UI's LAN ingress.
- `homepage/homepage.yaml`: Scrape Job Manager group (UI at http://sjm.local).

### Changed
- scrape-job-manager chart (`ui.enabled: true` in its `values-prod.yaml`, LAN ingress only): UI
  Deployment/Service/Ingress + ServiceAccount with read-CR and patch-annotation RBAC now deploy to
  namespace `scrape-job-manager`. No OIDC while LAN-only: the dashboard is reachable without
  sign-in from the home network.

## 2026-10-11 - webdoc public at webdoc.danwils.com

### Added
- `argocd/webdoc.yaml`: webdoc (chart `helm/webdoc` in `dwilson2547/webdoc`, `main`) into namespace
  `webdoc`; image `dwilson2547/webdoc:0.1.0`. Public on pubsecure (letsencrypt-prod, external-dns);
  public domains are readable signed out, everything else needs an authentik session.
- Homepage (Tools) and homepage-public entries.

## 2026-10-11 - webdoc authentik client and database

### Added
- `authentik/blueprints/webdoc.yaml` (+ kustomization, `AUTHENTIK_WEBDOC_CLIENT_SECRET` in
  `authentik/values.yaml`): confidential OIDC client `webdoc`, code flow, per-provider issuer, any
  approved user may sign in; group `webdoc-admins` (membership by hand), whose members are webdoc
  admins via the profile scope's `groups` claim. Validated with the importer in the worker.
- `postgres/init-webdoc.sql`: role and database `webdoc` on the pgvector postgres
  (`postgres-pgvector-0`), owned by `webdoc`, `CONNECT` revoked from `PUBLIC`, `vector` extension
  created for webdoc's planned semantic search. Run by hand; schema created by the app's migrations.
- Namespace `webdoc`; secrets `webdoc-db`, `webdoc-oidc` (namespace `webdoc`) and
  `authentik-webdoc-oidc` (namespace `authentik`), applied by hand; template in
  `example-secrets/webdoc/secret.yml`. No Argo app yet.

## 2026-10-11 - gyopart prod

### Added
- `argocd/gyopart.yaml`: gyopart prod (`main`, `values.yaml`, namespace `gyopart`) — the site on
  `gyopart.local` against the prod databases, and the parts-direct updater (16 manufacturer sites) run by
  scrape-job-manager. The prod databases were loaded and migrated first; the earlier `gyopart.yaml` was
  never applied and was removed in the app-of-apps cleanup.

## 2026-10-11 - VPN proxy DNS

### Fixed
- `vpn/deployment.yml`: `dnsPolicy: None`. The pod's resolv.conf led with the cluster DNS service, which
  is unreachable from behind the tunnel, and `ndots:5` expanded every lookup into search-domain queries,
  so Privoxy failed lookups in bursts when NordVPN's resolvers were slow and scrapes stopped with
  `ERR_TUNNEL_CONNECTION_FAILED`. Now NordVPN's two resolvers plus 1.1.1.1, `ndots:1`.

## 2026-10-11 - VPN proxy reachable from pods

### Fixed
- `vpn/deployment.yml`: `LOCAL_NETWORK` now includes the pod network (`10.1.0.0/16`). The proxy pod's
  default route is the tunnel and it only had return routes for the LAN, so replies to in-cluster
  clients left through `tun0` and their connections timed out — no pod (browserless, the parts-direct
  updater) could use the proxy; only LAN clients and `kubectl port-forward` worked.

## 2026-10-11 - VPN proxy: recover from dead servers, real liveness probe

### Fixed
- The NordVPN proxy had been stuck on a retired server (`us11782`): OpenVPN soft-restarts against the
  same server forever and the load cron ignores servers with empty stats, so every request through
  the proxy returned 500 (it fails closed — nothing leaked). Deleting the pod picked a fresh server.
- Image (`tools/nordvpn-proxy`, `dwilson2547/nordvpn-proxy:latest`): `--connect-retry-max 3` so OpenVPN
  exits on a dead server and the wrapper picks a new recommended one; `healthcheck.sh` now requires
  routes via `tun0` and a real exit IP through Privoxy (it used to pass with the tunnel down).
- `vpn/deployment.yml`: liveness probe on that healthcheck (every 5 min, restart after 2 failures),
  replacing the commented-out probe on NordVPN's `vpn/check/full`, which now only answers
  `{"status": "deprecated"}`.

## 2026-10-11 - gyopart prod databases

### Added
- `postgres/init-gyopart.sql`: role `gyopart` owning `parts_interchange` and `junkyard_inventory` on the
  prod postgres, plus `pg_trgm` (superuser-only) for the parts data. Mirrors dev's single-role layout.
  Hand-run with the password as a psql variable; Secrets created by hand in namespace `gyopart`.
  `parts_interchange` is then filled by copying dev; `junkyard_inventory` is migrated by the chart.

## 2026-10-11 - nodewright attachments bucket

### Added
- `example-secrets/nodewright/secret.yml`: template for `nodewright-bucket-credentials`
  (`S3_ACCESS_KEY` / `S3_SECRET_KEY`, AIStor bucket `nodewright`), applied by hand. Used by
  nodewright 0.4.0 attachments.

## 2026-10-11 - nodewright public at nodewright.danwils.com

### Added
- `argocd/nodewright.yaml`: nodewright (chart `helm/nodewright` in `dwilson2547/nodewright`, `main`) into
  namespace `nodewright`. Diagram editor on JSON Canvas; image `dwilson2547/nodewright:0.1.0`. Public on
  pubsecure (letsencrypt-prod, external-dns); everything past health/config/sign-in needs an authentik session.
- `authentik/blueprints/nodewright.yaml` (+ kustomization, `AUTHENTIK_NODEWRIGHT_CLIENT_SECRET` in
  `authentik/values.yaml`): confidential OIDC client `nodewright`, code flow, per-provider issuer, any
  approved user may sign in. Validated with the importer in the worker before pushing.
- `nodewright` role and database on the cluster postgres (namespace `postgres`), owned by `nodewright`,
  `CONNECT` revoked from `PUBLIC`.
- Secrets `nodewright-db`, `nodewright-oidc` (namespace `nodewright`) and `authentik-nodewright-oidc`
  (namespace `authentik`), applied by hand; template in `example-secrets/nodewright/secret.yml`.
- Homepage (Tools) and homepage-public entries.

## 2026-10-10 - scrape-job-manager run-history database

### Added
- `postgres/init-scrape-job-manager.sql`: role + database `scrape_job_manager` on the prod postgres for
  the scraper operator's run history. Run by hand as the superuser in `postgres-0`; the password is a
  psql variable, and the connection URL goes into the hand-made `scrape-job-manager-db` Secret (command
  in the file's header). The operator creates its own tables.

## 2026-10-10 - scrape-job-manager operator

### Added
- `argocd/scrape-job-manager.yaml`: the scraper operator (chart in `dwilson2547/scrape_job_manager`,
  `main`, `values-prod.yaml`) into namespace `scrape-job-manager`. Installs the cluster-wide CRDs
  `scrapepools` / `scrapers` / `scrapejobs.scrape.danwils.com` and a ClusterRole to create Jobs in any
  namespace. Needs the `repo-scrape-job-manager` repository secret (SSH, same pattern as
  `repo-photo-dump`). No ScrapeJobs yet; the gyopart-dev pilot follows.

## 2026-10-10 - web-tools 1.0.1: OSM tiles blocked

### Fixed
- geojson-editor showed OSM "Access blocked" (403) tiles: the image sent `Referrer-Policy: no-referrer`
  and OSM's tile usage policy rejects requests with no Referer. Now `strict-origin-when-cross-origin`.

## 2026-10-10 - web-tools public at tools.danwils.com

### Added
- `web-tools/` + `argocd/web-tools.yaml`: 13 static browser utilities (source `apps/web-tools` in the
  workspace) in one nginx image `dwilson2547/web-tools:1.0.0`, served at https://tools.danwils.com on
  pubsecure (letsencrypt-prod, external-dns). No auth: the tools are client-side only. No `.local` host,
  because they rely on `navigator.clipboard` / `crypto.subtle`, which need an HTTPS origin.
- Homepage (Tools) and homepage-public (Tools) entries linking to it.

## 2026-10-10 - ArgoCD: restart argocd-server after enabling OIDC

### Fixed
- SSO login looped back to `/login` with `x509: certificate signed by unknown authority`. The session
  manager's OIDC discovery client is built once at startup and trusted only ArgoCD's self-signed
  certificate, because OIDC was not configured then. Restarted argocd-server; `docs/argocd_access.md` and
  `argocd-server/argocd-cm-patch.yaml` now say to restart after any `oidc.config` change, and the doc has
  a troubleshooting section.

## 2026-10-10 - Cluster DNS: CoreDNS restarted to drop stale upstream 192.168.0.30

### Fixed
- `kube-system/coredns` was still forwarding to 192.168.0.30 (from its resolv.conf at pod creation, 136
  days ago), a BIND server with an old `danwils.com` zone that returns NXDOMAIN for `auth.danwils.com`.
  This broke ArgoCD SSO session verification and could intermittently break any in-cluster client of
  `*.danwils.com`. Restarted; see `docs/issues/2026_10_10_coredns_stale_upstream_bind.md`.

## 2026-10-10 - ArgoCD public at argocd.danwils.com, sign-in through authentik

### Added
- `authentik/blueprints/argocd.yaml`: confidential OIDC provider + application `argocd` (client id
  `argocd`, redirects `https://argocd.danwils.com/auth/callback` and `http://argocd.local/auth/callback`),
  groups `argocd-admins` (role:admin) / `argocd-viewers` (role:readonly), application bound to both.
  Client secret from the hand-applied `authentik-argocd-oidc` Secret via `!Env`; ArgoCD reads the same
  value from `argocd-oidc-authentik` (argocd ns, `part-of: argocd` label). Templates in `example-secrets/`.
- `argocd-server/ingress-public.yaml` (applied by hand): `argocd.danwils.com` on pubsecure with
  letsencrypt-prod + external-dns, and a `deny-all` Middleware returning 403 for the password-login
  endpoints (`/api/v1/session`, `/session.SessionService/Create`) on the public host only.
- `argocd-server/argocd-cm-patch.yaml`, `argocd-rbac-cm-patch.yaml` (merge-patched by hand): `url`,
  `additionalUrls`, `oidc.config`, group-to-role mapping.
- `docs/argocd_access.md`: where every piece lives, and how to re-verify the login block after upgrades.
- Public homepage: ArgoCD.

### Changed
- The local `admin` account stays enabled as a LAN-only break-glass login (`argocd.local`).

## 2026-10-10 - Public homepage: GitHub and registry links

### Changed
- `homepage-public`: the single GitHub bookmark is replaced by the internal homepage's link groups:
  GitHub (All Repos, cluster_config) and Registries (Docker Hub, PyPI). gyopart is left out because it
  is not a public service.

## 2026-10-10 - DanWiki public at danwiki.danwils.com, sign-in through authentik

### Added
- `authentik/blueprints/danwiki.yaml`: confidential OIDC provider + application `danwiki` (client id
  `danwiki`, code flow, redirect `https://danwiki.danwils.com/api/auth/oidc/callback`) and groups
  `danwiki-admins` (site admin) / `danwiki-creators` (may create wikis). No policy binding: any approved
  authentik user may sign in; per-wiki roles stay in DanWiki. Client secret from the hand-applied
  `authentik-danwiki-oidc` Secret via `!Env`; the app reads the same value from `danwiki-oidc`
  (danwiki ns). Templates in `example-secrets/`.
- Public homepage: DanWiki.

### Changed
- DanWiki's chart (app repo) now serves only https://danwiki.danwils.com (pubsecure, letsencrypt-prod,
  external-dns) and has no password login. Internal homepage links updated.
- `danwiki-app-secrets` `SECRET_KEY` (hand-applied) was still the template placeholder; rotated, since it
  now signs the OIDC state cookie on a public host.

### Removed
- `dns/dns.yaml`: the `danwiki.local` zone, which no Ingress serves any more.

## 2026-10-10 - Grafana public at grafana.danwils.com, sign-in through authentik

### Added
- `authentik/blueprints/grafana.yaml`: confidential OIDC provider + application `grafana` (client id
  `grafana`, code + refresh grants, redirect `https://grafana.danwils.com/login/generic_oauth`) and
  groups `grafana-admins` / `grafana-editors` / `grafana-viewers`. The application is bound to the three
  groups, so anyone in none of them is refused by authentik. Client secret from the hand-applied
  `authentik-grafana-oidc` Secret via `!Env`; Grafana reads the same value from `grafana-oidc`
  (monitoring ns). Templates in `example-secrets/authentik/` and `example-secrets/monitoring/`.
- Public homepage: Grafana.

### Changed
- `monitoring/helm-values/prometheus-values.yaml`: Grafana `generic_oauth` against authentik, auto
  sign-in, login form disabled, anonymous off, `root_url` https://grafana.danwils.com. Role from groups at
  every sign-in (admins -> GrafanaAdmin, editors -> Editor, viewers -> Viewer), strict. Basic auth left on
  for the API: the datasource sidecar reloads with the chart's admin credentials.
- `monitoring/manifests/ingress.yaml`: Grafana served only at grafana.danwils.com (pubsecure,
  letsencrypt-prod, external-dns). `monitoring.local` and `grafana.scrapestack.local` dropped.
- Internal homepage: Grafana links to grafana.danwils.com.

## 2026-10-10 - photo-dump prod at photo-dump.danwils.com

### Added
- `argocd/photo-dump.yaml`: photo-dump prod from the app repo's `main`, `values-prod.yaml`, namespace
  `photo-dump`. Public (pubsecure, letsencrypt-prod, external-dns). Sign-in only through authentik.
- Prod data starts empty: database + role `photo_dump` on prod `postgres` (role owns the database,
  password from the secret over stdin) and a new private bucket `photo-dump-prod` on the object store
  (192.168.0.15:9768); images reach the browser as presigned links from the API. Hand-applied secrets
  in `photo-dump`: `postgres-photo-dump-creds`, `photo-dump-bucket-creds`, `jwt-photo-dump-creds`,
  `photo-dump-oidc-creds`.
- `authentik/blueprints/photo-dump.yaml`: groups `photo-dump-editors` and `photo-dump-creators` beside
  `photo-dump-admins`; the app sets each user's role from them at every sign-in (Admin / Moderator /
  User, none = Viewer). Prod redirect URI added; dev's kept.
- Public homepage: Photo Dump.

### Changed
- Internal homepage: Photo Dump links to prod; dev entries removed.

### Removed
- `dns/dns.yaml`: the `photo-dump.local` zone, which no Ingress served.

## 2026-10-10 - authentik: photo-dump OIDC application

### Added
- `authentik/blueprints/photo-dump.yaml`: confidential OIDC provider + application `photo-dump`
  (client id `photo-dump`, scopes openid/email/profile, RS256 signed, per-provider issuer
  `https://auth.danwils.com/application/o/photo-dump/`), redirect URI
  `http://photo-dump-dev.local/api/auth/oidc/callback`, and group `photo-dump-admins`. Client secret from
  the hand-applied `authentik-photo-dump-oidc` Secret via `!Env`.

## 2026-10-10 - authentik: Google sign-up with admin approval, mail, real client IPs

### Added
- `authentik/blueprints/` (kustomize ConfigMap, third source of `argocd/authentik.yaml`, mounted via
  `blueprints.configMaps`):
  - `signup.yaml`: Google OAuth source (`/source/oauth/callback/google/`) with "Sign in with Google" on
    the default login page. New Google users go through `danwils-source-enrollment`, which creates them
    **inactive** and ends on a "waiting for approval" page; approve by activating the user. Matching is
    by Google identifier, so no existing account is linked by email.
    Fixed the same day: the pending page was a Deny stage, which aborts the flow before authentik's
    appended PostSourceStage saves the user's Google link, so an approved user could never sign in with
    Google again. It is now an info prompt; the flow completes and the user stays inactive.
  - `notify-new-users.yaml`: every created user notifies the `authentik Admins` group by email and in
    the UI.
- Gmail SMTP (`smtp.gmail.com:587`, TLS). Username, app password and From are in the hand-applied
  `authentik-smtp` Secret (optional; mail is off until it exists). Google client in
  `authentik-google-oauth`. Templates: `example-secrets/authentik/smtp-and-google.yml`.

### Changed
- `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS`: defaults plus Cloudflare's ranges. With only the Traefik
  change, authentik logged the Cloudflare edge IP (104.22.62.62, 172.70.50.41) as the client.

## 2026-10-10 - Real client IPs on the public entrypoints

### Changed
- `traefik/values.yaml`: `traefik-public` (192.168.0.65) uses `externalTrafficPolicy: Local`, and
  `pubweb`/`pubsecure` trust `X-Forwarded-For` from Cloudflare's published ranges only. Before this,
  every public request reached backends with a node IP (192.168.0.35) as its source — measured in
  authentik's request log — so per-IP features (authentik's login reputation) would treat all
  visitors as one. LAN entrypoints unchanged.

## 2026-10-10 - authentik identity provider at auth.danwils.com

### Added
- `authentik/values.yaml`, `argocd/authentik.yaml`: authentik 2026.8.3 (Helm chart), namespace
  `authentik`, public at `auth.danwils.com` (pubsecure, letsencrypt-prod, external-dns). Central
  sign-in for cluster services over OIDC; apps keep their own sessions and permissions.
- Uses the shared `postgres/postgres`: database + role `authentik` created by hand (role password
  from the secret over stdin, role owns the database). No Redis: authentik dropped it in 2025.10.
- `example-secrets/authentik/secret.yml`: `authentik-secrets` (secret key, DB password, bootstrap
  admin). Bootstrap creates `akadmin` on first start so the initial-setup flow is never exposed on
  the public hostname.
- Homepage: Authentik admin link in the Cluster group.

## 2026-10-10 - All ArgoCD Applications centralized; app-of-apps root

### Added
- `bootstrap/apps.yaml`: app-of-apps root `apps` syncing `argocd/` (`selfHeal`, `prune: false`). Adding or
  editing an Application is now a git push; only the root is applied by hand.
- `argocd/scrape-stack.yaml`, `argocd/scrape-stack-dev.yaml`: moved from the scrape_stack repo. All
  Applications now live here; charts stay in their app repos. scrape-stack-dev is unchanged live.
- scrape-stack prod (namespace `scrape-stack`) is deployed for the first time. Empty databases
  `request_auth`, `webcache`, `imgcache`, `filecache`, `vidcache` created on prod `postgres` (services
  create their own tables). Needs the `postgres-credentials` secret in `scrape-stack`. Its user had no
  role on prod postgres (auth failures until created); the role was created from the secret over stdin and
  given ownership of the five databases (PG17: ownership is what grants CREATE on `public`). Verified: all
  10 pods Running, all six `*.scrapestack.local` hosts return 200, gRPC LB on .62.

### Removed
- `argocd/gyopart.yaml`, `argocd/danwiki-dev.yaml`, `argocd/photo-dump.yaml`: never applied, so nothing
  was running; deleted rather than auto-deployed by the root app.

### Changed
- `argocd/ingress.yaml` → `argocd-server/ingress.yaml`. It holds argocd-server's ingress and
  `server.insecure` ConfigMap, not an Application, so it stays out of the root app's path and is still
  applied by hand.

## 2026-10-10 - canvas-viewer published at canvas-viewer.danwils.com

### Added
- `canvas-viewer/deployment.yml`: separate `canvas-viewer-public` Ingress (pubsecure, letsencrypt-prod,
  external-dns label + target `danwils.com`). The `.local` Ingress is unchanged.
- Public homepage: Tools group with Canvas Viewer.

### Fixed
- external-dns v0.23 reads annotations under `external-dns.kubernetes.io/` only (legacy
  `external-dns.alpha.` prefix disabled by default). The alpha target annotation was ignored, the target
  fell back to the Ingress IP .60, and exclude-target-net dropped it, so no record was created and nothing
  was logged. Switched the annotation and the docs (CLAUDE.md, values comment, k8s-argocd skill).

### Changed
- Image 1.0.0 -> 1.1.0: nginx now sends `Content-Security-Policy` (`default-src 'none'`, inline
  script/style only, `connect-src 'self'`, `frame-ancestors 'none'`), `nosniff` and `no-referrer`.
  `connect-src 'self'` stops `?src=` links from loading another origin's content into the viewer.

---

## 2026-10-10 - external-dns for public danwils.com records

### Added
- `argocd/external-dns.yaml` + `external-dns/values.yaml`: external-dns chart 1.23.0 (v0.23.0), Cloudflare
  provider, namespace `external-dns`. Ingress source only, opt-in by label `dns.danwils.com/public=true`,
  domain filter `danwils.com`, records proxied, policy `sync` with TXT registry (owner `home-cluster`,
  prefix `_extdns-%{record_type}.`), private target ranges excluded.
- Token secret `cloudflare-api-token-danwils` in `external-dns`, applied by hand; template in
  `example-secrets/external-dns/secret.yml`.

### Notes
- Replaces the planned agent-run `cf-cname` script: publishing is a git change on the Ingress, and no
  agent holds a Cloudflare token.

---

## 2026-10-10 - Separate public ingress (traefik-public, 192.168.0.65)

### Fixed
- Forwarding WAN 80/443 to Traefik's .60 exposed every internal Ingress to the internet: Traefik
  bound all routers to all entrypoints, so a request to the public IP with `Host: home.cluster.local`
  returned the internal homepage. The router forward was moved to .65 (nothing listening) as soon as
  this was seen.

### Added
- `traefik/values.yaml`: entrypoints `pubweb` (redirects to https) and `pubsecure` (TLS) exposed only on a
  second LoadBalancer Service `traefik-public` pinned to 192.168.0.65. `web`/`websecure` are now
  `asDefault`, so Ingresses that name no entrypoint stay on .60 / LAN only.
- `homepage-public` Ingress opts in with `router.entrypoints: pubsecure`.
- Traefik DaemonSet `updateStrategy` maxSurge 0 / maxUnavailable 1: with hostPorts 80/443 the chart
  default (surge 1) left the first new pod Pending ("didn't have free ports"); any Traefik change would.

---

## 2026-10-10 - Public landing page at danwils.com

### Added
- `homepage-public/` + `argocd/homepage-public.yaml`: a second homepage instance (pinned v2.4.0) at
  `https://danwils.com`, IngressClass `traefik`, TLS from `letsencrypt-prod` (secret `danwils-com-tls`).
- Deliberately bare: no ServiceAccount token, no kubernetes mode, no widgets. Services are added to it
  one at a time as they are made public; the internal homepage (dev instances, .local) stays internal.

### Notes
- Reached via the Cloudflare-proxied `danwils.com` A record (ddclient) → router 80/443 → Traefik 192.168.0.60.

---

## 2026-10-10 - Adopt Traefik and MetalLB into ArgoCD

### Added
- `argocd/traefik.yaml` + `traefik/values.yaml`: Traefik chart 37.4.0 (v3.6.2), release `traefik`,
  namespace `ingress`, values copied unchanged from the microk8s ingress addon's Helm release.
- `argocd/metallb.yaml` + `metallb/`: unmodified upstream `metallb-native` v0.15.2 manifest plus
  `pool.yaml` (IPAddressPool `192.168.0.60-192.168.0.85`, L2Advertisement), via kustomize.
- `Prune=false,Delete=false` on MetalLB CRDs, namespace, pool and L2Advertisement.
- Traefik's IP `192.168.0.60` pinned in `traefik/values.yaml` (`service.annotations`); it had been set by
  a hand-run `kubectl annotate` on 2026-05-10 and existed nowhere in git.

### Notes
- Adopted in place: `kubectl diff` of both renders against the live cluster was empty apart from the
  added Argo annotations, so no pods restarted. First sync manual, then automated.
- Warning added to `CLAUDE.md`: never `microk8s disable ingress|metallb`.

---

## 2026-10-10 - ddclient restarts on secret change

### Changed
- `dns/ddclient.yml`: Reloader annotation for `ddclient-secret`. linuxserver/ddclient reads
  `/defaults/ddclient.conf` only at container start, so a hand-applied secret edit previously sat unused
  (the pod ran 140 days on a config whose token had expired).
- `ddclient-secret` (hand-applied) now updates only `danwils.com`.

---

## 2026-10-10 - cert-manager under ArgoCD

### Added
- `argocd/cert-manager.yaml`: jetstack chart v1.21.2 (values `cert-manager/values.yaml`, CRDs installed
  and kept on delete) plus `cert-manager/issuers/` in one multi-source app, namespace `cert-manager`.
- ClusterIssuers `letsencrypt-staging` and `letsencrypt-prod`: ACME DNS-01 via Cloudflare for
  `danwils.com`. Token secret `cloudflare-api-token-danwils` (key `api-token`; one secret per zone) applied by hand; template in
  `example-secrets/cert-manager/secret.yml`.

### Removed
- The microk8s cert-manager addon and its namespaced `default/letsencrypt` Issuer (HTTP-01) were disabled
  by hand before this; the stale `cert-manager-webhook-ca` secret it left behind was deleted.

### Notes
- Traefik (LB `192.168.0.60`, namespace `ingress`) is the microk8s ingress addon's Helm release
  (chart 37.4.0, Traefik v3.6.2), not managed here. The `public` (default) and `nginx` IngressClasses
  come from that addon.
- `kubernetes/cert manager/` is the legacy, unsynced predecessor; superseded by the above.

---

## 2026-10-10 - Deploy canvas-viewer

### Added
- `canvas-viewer/` (Deployment, Service, Ingress `canvas-viewer.local`) and `argocd/canvas-viewer.yaml`
  (namespace `canvas-viewer`). Image `dwilson2547/canvas-viewer:1.0.0`, built from the workspace's
  `meta/canvas-viewer/Dockerfile` (nginx-unprivileged serving the single `index.html`).
- DNS zone `canvas-viewer.local` → Traefik (192.168.0.60).
- Homepage entry under Tools.

### Notes
- Manifests live here rather than in a project chart: canvas-viewer is a plain folder in the
  workspace repo, not its own repo. Release = rebuild/push a new tag and bump it in `deployment.yml`.

---

## 2026-10-02 - dxf-converter v2: database

### Added
- `dxfconv` role and database on the cluster postgres (namespace `postgres`), owned by `dxfconv`.
- Secret `dxf-converter-db` (namespace `dxf-converter`, key `DATABASE_URL`), applied by hand;
  template added to `example-secrets/dxf-converter/secret.yml`.

### Notes
- Consumed by dxf-converter 2.0.0's chart (`accounts.*` in `helm/dxf-converter/values.yaml`),
  together with `dxf-converter-bucket-credentials`.

---

## 2026-10-02 - dxf-converter v2 bucket credentials template

### Added
- Added `example-secrets/dxf-converter/secret.yml`: template for `dxf-converter-bucket-credentials`
  (namespace `dxf-converter`) with the access/secret key for the `dxf-converter` bucket on AIStor.

### Notes
- AIStor's S3 API is `http://192.168.0.10:30320` (plain HTTP); `:30321` is the web console. Both
  were reachable from a pod in the `dxf-converter` namespace on 2026-10-02.
- Not yet consumed by the chart; dxf-converter v2 (saved scans) will read it.

---

## 2026-09-25 - Deploy dxf-converter and build-sim

### Added
- Added `argocd/dxf-converter.yaml` (chart `helm/dxf-converter` in `dwilson2547/dxf-converter`, namespace `dxf-converter`) and `argocd/build-sim.yaml` (chart `helm/build-sim` in `dwilson2547/drone-build-sim`, namespace `build-sim`).
- Added `dxf-converter.local` and `build-sim.local` zones to `dns/dns.yaml` (apex + wildcard → Traefik at 192.168.0.60).
- Added a `Tools` group to the homepage with both UIs.

### Notes
- Images are public on Docker Hub (`dwilson2547/dxf-converter`, `dwilson2547/build-sim-{backend,frontend}`), `:latest` with `pullPolicy: Always`.
- build-sim keeps its SQLite database on a 1Gi `nfs-dataset` PVC.

---

## 2026-06-20 - Add TimescaleDB service

### Added
- Added `timescaledb/` manifests with a dedicated `timescaledb` namespace, single-replica StatefulSet (`timescale/timescaledb:2.16.1-pg16`), PVC-backed storage on `nfs-dataset`, and internal service on port 5432.
- Added `argocd/timescaledb.yaml` to register TimescaleDB with ArgoCD, including `ignoreDifferences` for StatefulSet `volumeClaimTemplates`.
- Added `example-secrets/timescaledb/secret.yml` template for `timescaledb-credentials`.

### Notes
- TimescaleDB follows the same stateful sync posture as postgres (no automated prune/self-heal in the ArgoCD app spec).

---

## 2026-06-20 - Move kreceiver and mqtt DNS placement to pub-sub

### Changed
- Moved `kreceiver` and `mqtt` DNS records from `db.robo-services.local` to `db.pub-sub.local` in `dns/dns.yaml`.
- Updated `argocd/robo-services.yaml` to disable `receiver` and `mosquitto` in the robo-services Helm release.
- Kept `ntrip` and `registry` records in `db.robo-services.local`.
- Bumped SOA serials for both affected zones.

### Added
- Added `kreceiver` and `mosquitto` manifests directly to `pub-sub/deployment.yml` (ConfigMap, Deployment, and LoadBalancer Services in `pub-sub` namespace).
- Added `example-secrets/pub-sub/kreceiver-secret.yml` as the `pub-sub` namespace template for `kreceiver-secret`.

---

## 2026-06-20 - RTK caster service for base-station corrections

### Added
- Added `rtk-caster/deployment.yml` with a dedicated `rtk-caster` namespace, a lightweight in-cluster NTRIP caster, runtime config map (`BASE1` mountpoint), and a TCP `LoadBalancer` service on `192.168.0.72:2101`.
- Added `rtk2go-relay` deployment in `rtk-caster/deployment.yml` to relay the local `BASE1` stream to RTK2Go as an NTRIP SOURCE client with automatic reconnect.
- Added `argocd/rtk-caster.yaml` so ArgoCD manages the new caster service.
- Added `example-secrets/rtk-caster/secret.yml` template for source/client credentials and RTK2Go relay credentials.
- Added `ntrip.robo-services.local -> 192.168.0.72` to `dns/dns.yaml`.
- Added an "NTRIP Caster" entry under "Robo Services" in `homepage/homepage.yaml`.

### Notes
- The caster expects the base station to push using NTRIP SOURCE auth to mountpoint `BASE1`.
- The RTK2Go relay consumes the local mountpoint and publishes upstream; set `rtk2go_mountpoint` and `rtk2go_source_password` in the secret to activate successful upstream publishing.
- ArgoCD `Application` manifests still require manual apply: `kubectl apply -f argocd/rtk-caster.yaml`.

---

## 2026-05-30 - Registry DNS and homepage entry

### Added
- Added `registry IN A 192.168.0.60` to `db.robo-services.local` zone in `dns/dns.yaml` — routes `registry.robo-services.local` to the Nginx ingress controller
- Added "Robo Services" group to `homepage/homepage.yaml` with a Registry entry pointing at `http://registry.robo-services.local`

---

## 2026-05-27 - playbooks directory and microk8s node runtime failure

### Added
- Created `playbooks/` directory for procedural runbooks; added `playbooks/pods-stuck-container-creating.md` — step-by-step diagnosis and fix for pods stuck in ContainerCreating on k8s-main, covering bad cached manifests, hanging image pulls, and broken containerd

---

## 2026-05-27 - microk8s node runtime failure and postgres NFS fsGroup fix

### Fixed
- Documented recurring microk8s containerd failure on k8s-main (node appears Ready but silently drops all new pods); fix is `microk8s stop && microk8s start` — see [docs/issues/2026_05_27_microk8s_main_node_runtime_failure.md](docs/issues/2026_05_27_microk8s_main_node_runtime_failure.md)
- Added syslog analysis section to microk8s issue doc: root cause for this specific incident was Docker Hub connectivity failures (HTML error responses cached as manifests, then EOF on pulls — 0 bytes read over 12+ min), NOT broken containerd sandbox creation; containerd was creating sandboxes successfully throughout
- Removed `fsGroup: 999` from all four postgres StatefulSets — NFS root_squash prevents kubelet from chowning volumes at pod start, breaking postgres when rescheduled to a new node

---

## 2026-05-25 - Iggy Web UI probe path fix

### Fixed

- Pointed the Iggy Web UI health probes and homepage link at the real `/auth/sign-in` entry route so the pod becomes ready and the ingress can serve traffic again — see [docs/issues/2026_05_25_iggy_web_ui_probe_root_404.md](docs/issues/2026_05_25_iggy_web_ui_probe_root_404.md)

---

## 2026-05-25 - robo-services ArgoCD app and DNS zone

### Added

- Added `argocd/robo-services.yaml` to deploy the external `dwilson2547/robo-services` repo from `helm/robo-services`
- Added `robo-services.local` to `dns/dns.yaml` with an explicit `kreceiver.robo-services.local -> 192.168.0.70` record for the UDP receiver LoadBalancer

### Notes

- `robo-services` follows the same external-repo ArgoCD pattern as `gyopart`: the chart lives in its own repo while `cluster_config` owns the cluster registration and DNS

---

## 2026-05-25 - Pub-sub namespace and Iggy ArgoCD app

### Added

- Added `pub-sub/deployment.yml` with a dedicated `pub-sub` namespace, PVC-backed single-node Iggy deployment, internal Service, and config wiring
- Added `argocd/pub-sub.yaml` so ArgoCD can manage the new pub-sub stack
- Added `example-secrets/pub-sub/secret.yml` as the pre-provisioned template for the Iggy root password

### Notes

- The initial cluster shape keeps Iggy in `cluster_config` as dedicated shared infrastructure under `pub-sub`, while staying small enough to avoid a separate chart for now
- Real `iggy-secret` values are still expected to be created manually before or shortly after the ArgoCD application is applied

---

## 2026-05-25 - Todo Store ingress sync fix

### Fixed

- Corrected the mis-indented backend service ports in `ingress-todo-store` so ArgoCD could create the Todo Store route — see [docs/issues/2026_05_25_todo_store_ingress_port_indentation.md](docs/issues/2026_05_25_todo_store_ingress_port_indentation.md)

---

## 2026-05-25 - Todo Store added to ai-services

### Added

- Added Todo Store API/UI to `ai-services/deployment.yml` with a shared PVC, nginx UI override, and `/api` ingress routing via the existing `ai-services-strip-api-prefix` middleware
- Added `todo.ai-services.local` to the `ai-services.local` DNS zone in `dns/dns.yaml`
- Added Todo Store to the AI Services group in `homepage/homepage.yaml`

---

## 2026-05-24 - Homepage dashboard, gyopart deployment, and cluster.local DNS zone

### Homepage (gethomepage.dev)

Deployed at `home.cluster.local` via `homepage/homepage.yaml`. Full manifest
includes Namespace, ServiceAccount, ClusterRole/Binding (read access to pods,
nodes, namespaces, ingresses, ingressroutes), ConfigMap, Deployment, Service,
and Ingress. All configuration lives in the ConfigMap — edit and push to
update the dashboard without rebuilding any image.

**Groups configured**

| Group | Services |
|-------|----------|
| Gyopart | UI, API docs, Admin |
| Gyopart Dev | UI, API docs, Admin |
| Scrape Stack | Cache Browser, Auth, Webcache/Imgcache/Vidcache/Filecache APIs |
| Scrape Stack Dev | Same, on scrapestack-dev.local |
| AI Services | AI Notes, AI Playbooks |
| Cluster | ArgoCD, Grafana, SearXNG |
| Infrastructure | Router (192.168.0.1), TrueNAS SSD (192.168.0.10), Unraid (192.168.0.15), HPC (192.168.0.50) |

**Bookmarks:** GitHub (gyopart, cluster_config, all repos), Docker Hub, PyPI.

ArgoCD app applied manually: `kubectl apply -f argocd/homepage.yaml`

### cluster.local DNS zone

Added `cluster.local` as the central zone for cluster-wide services not tied
to a specific stack. Wildcard `* IN A 192.168.0.60` means any new subdomain
resolves to Traefik without a further DNS update. Also added a wildcard to
`monitoring.local` for the same reason.

### gyopart ArgoCD applications

Added `argocd/gyopart.yaml` (namespace: `gyopart`, targetRevision: `main`) and
`argocd/gyopart-dev.yaml` (namespace: `gyopart-dev`, targetRevision: `dev`).
Both point at `https://github.com/dwilson2547/gyopart.git` (public repo, HTTPS).
Applied manually — these are not auto-discovered from the folder.

Added DNS zones `gyopart.local` and `gyopart-dev.local` (both wildcard → Traefik).

### ai-services ingress (StripPrefix fix)

Added Traefik `StripPrefix` middleware for the `/api` path on ai-notes and
ai-playbooks ingresses. Without it, the prefix was forwarded to the upstream
FastAPI service and all `/api/*` routes returned 404.

---

## 2026-05-24 - Onboard remaining services to ArgoCD

Added ArgoCD applications for dns, monitoring, and postgres. Also added
searxng and vpn (committed separately earlier in the session).

**Applications added**

| App | Path | Sync |
|-----|------|------|
| searxng | `searxng/` | Automated (prune + selfHeal) |
| vpn | `vpn/` | Automated (prune + selfHeal) |
| dns | `dns/` | Automated (prune + selfHeal) |
| monitoring | `monitoring/` | Automated (prune + selfHeal) |
| postgres | `postgres/` | **Manual** — live data, no automated reconciliation |

**Structure decisions**

- ddclient merged into `dns/` — both services share the `dns` namespace;
  a single app avoids two apps competing over the same Namespace resource
- `monitoring/helm-values/` subdirectory holds Loki and Tempo Helm install
  reference values; ArgoCD does not recurse into subdirectories so these
  are excluded from sync automatically
- Postgres app uses `ignoreDifferences` on `StatefulSet/spec/volumeClaimTemplates`
  to prevent ArgoCD from flagging the immutable field as drift

**Secret handling**

All services follow the public-repo pattern: real secrets are pre-provisioned
manually with `kubectl apply` and are never committed. `example-secrets/<service>/secret.yml`
files serve as templates. `.gitignore` covers `**/secret.yml` (with negation
for `example-secrets/`), `**/example_secret.yml`, `**/.claude/`, `*.log`,
and `**/init-*.sql`.

**searxng migration note**

Original deployment used `search.danwils.com` with TLS via cert-manager and
`storageClassName: nfs-crucial`. Migrated to `search.local` (insecure, ingress
only), `nfs-dataset` storage class to match cluster default. Old resources
were manually deleted before sync due to immutable PVC storageClassName.

---

## 2026-05-22 - ArgoCD installation and ingress

Installed ArgoCD into the cluster and exposed the web UI at `argocd.local`.

**Installation**

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

**Configuration**

- Added `cluster/argocd/ingress.yaml`:
  - `argocd-cmd-params-cm` ConfigMap sets `server.insecure: "true"` so argocd-server serves plain HTTP
  - Ingress routes `argocd.local` → `argocd-server:80` via Traefik (`ingressClassName: nginx`)

**DNS**

- Updated `cluster/dns/dns.yaml` to incorporate the previously applied `coredns-patch-add-dev-zones.yaml` (patch file no longer needed)
- Added `argocd.local` zone to CoreDNS pointing apex `A` record at Traefik (`192.168.0.60`)
