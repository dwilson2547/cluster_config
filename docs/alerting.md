# Alerting

Prometheus rules come from kube-prometheus-stack (`monitoring/helm-values/prometheus-values.yaml`) plus the
PrometheusRules in this repo. Alertmanager mails dwilson2547@gmail.com through Gmail SMTP (secret
`alertmanager-smtp`, key `SMTP_PASSWORD`, copied into each namespace that holds an AlertmanagerConfig).

Muting an alert (silence, park, or git change) follows `docs/operating_standard.md` S0/S1.

## Routing

| Config | Namespace | Mails |
|---|---|---|
| `cluster-alerts` (`monitoring/manifests/cluster-alerts.yaml`) | monitoring | root route: every `critical`, plus a short list of warnings |
| `postgres-backup-email` (`monitoring/manifests/postgres-backup-alerts.yaml`) | postgres | `PostgresBackup*`, `PostgresRestoreTest*` |
| `secrets-backup-email` (`secrets-backup/alerts.yaml`) | secrets-backup | `SecretsBackup*` |
| `offsite-backup-email` (`offsite-backup/alerts.yaml`) | offsite-backup | `OffsiteBackup*` |

`cluster-alerts` is Alertmanager's root config (`alertmanagerSpec.alertmanagerConfiguration`), so it sees alerts
from every namespace. The namespaced configs only match alerts carrying their own namespace label (the operator
adds that matcher) and are evaluated first, so a backup alert is mailed once.

Warnings mailed by `cluster-alerts`: crashlooping pods, node not ready/unreachable/flapping, volume or node disk
filling, node memory, clock sync, deployment/statefulset replicas or rollouts stuck, failed Jobs, scrape targets
down. To mail another alert, add its name to the regex in the second route. Repeats every 24h while firing; a
resolved notice follows.

### Triage (incident-operator)

The `email` receiver of `cluster-alerts` also posts to incident-operator's in-cluster webhook
(`incident-operator-webhook.incident-operator.svc/alertmanager`, `sendResolved`). So every alert mailed by
`cluster-alerts` is also triaged: incident-operator collects read-only evidence, asks a local model through
gpu-scheduler, and mails one suggestion per incident (subject `[triage] …`). Details:
`infra/incident-operator/README.md`. Also posted to the same webhook:
- the three namespaced backup configs' receivers (`postgres-backup-email`, `secrets-backup-email`,
  `offsite-backup-email`), so backup job failures are triaged (runbook `backup-job-failed`);
- `ScrapeJobStale` and `ScrapeJobSuspended`, through the root config's `triage` receiver (webhook only, not mailed by
  Alertmanager: scrape-job-manager mails its own run failures).

incident-operator also reads Alertmanager's alert list (`/api/v2/alerts`, read-only, once a minute) to know which of
its open incidents still fire. A silence therefore shows on its page: a silenced alert's incident moves from "Still
firing" to "Muted in Alertmanager", and an incident whose alert left the list with no resolve notice is closed after
30 minutes. Before 2026-12-28 it only knew what the webhook told it, so a silenced alert (which never sends a resolve)
read as firing for good.

incident-operator's own alerts (`IncidentOperatorDown`, `IncidentOperatorTriageStalled`, `IncidentOperatorEmailFailing`,
from its chart) take the `email-direct` route: the same email without the webhook, since a stuck operator can't
triage its own outage.

`NodeLoadHighCPUIdle` (PrometheusRule `cluster-node-alerts` in `cluster-alerts.yaml`, warning, mailed): load over 2x a
node's cores while its CPU is under half busy, for 20 minutes: the NFS client wedge signature
(`docs/issues/2026_10_18_unraid_nfs_v41_client_wedge.md`). Backtested 2026-11-01 over 14 days: true only on
k8s-worker1 during the 2026-10-22 wedge (6.5 h from 07:30Z).

`CSIVolumeStatsFailing` (PrometheusRule `cluster-csi-alerts` in `cluster-alerts.yaml`, warning, mailed): kubelet's
NodeGetVolumeStats calls to a CSI driver keep failing on a node (over 2 in 10 minutes, for 5 minutes), one alert per
running or pending workload on that node that mounts a volume of that driver whose usage kubelet no longer reports
there (labels `node`, `driver_name`, `namespace`, `persistentvolumeclaim`, `owner_kind`, `owner_name`). The signature
of a stale mount (2026-12-05, a private project's SMB share; write-up in the private container repo).
Backtested 2026-12-05 over 10 days: true only for that project's worker on k8s-main during that event (16:55-17:15Z).
Triaged by incident-operator's `csi-stale-mount` runbook.

scrape-job-manager's own Jobs are left out of `KubeJobFailed`: they fail and retry as normal operation, and
scrape-job-manager mails on its own (`ScrapeJob*` alerts stay unmailed for the same reason; `ScrapeOperatorDown` is
critical and is mailed). A failed Job keeps `KubeJobFailed` firing until the Job is deleted.
That includes one-off test or inspection Jobs, so give them `ttlSecondsAfterFinished` of 600 or less: a failed
one is then gone before the alert's 15 minutes run out. (2026-12-08: a throwaway Iggy test Job kept for an hour
became incident 487.)

## Tower (Unraid)

`monitoring/manifests/tower-monitoring.yaml` scrapes Tower's node_exporter (Unraid plugin, `192.168.0.15:9100`) as
job `tower-node`, and its cAdvisor (`192.168.0.15:8080`) as job `tower-cadvisor`, keeping only CPU, memory and
network families and dropping cAdvisor's `container_label_*` labels. The `tower-node` job name keeps Tower out of
the chart's node-exporter rules and dashboards. If either exporter is unreachable, `TargetDown` fires and is mailed.
cAdvisor is an ordinary Unraid Docker container: it must have autostart on, or it stays down after every Unraid
reboot and `TargetDown{job="tower-cadvisor"}` fires (seen 2026-10-23 after an update reboot; autostart now on).

| Alert | Fires when | Mailed |
|---|---|---|
| `TowerConnectionCountHigh` | `node_nf_conntrack_entries` > 3000 for 10m (baseline < 100) | yes |
| `TowerContainerCPUHigh` | one container uses more than 6 of 12 cores for 30m (names the container) | yes |
| `TowerContainerCPUSustained` | one container's 1h average CPU is above 1 core, held for 2h; plex is skipped 06:00–12:00 UTC for its Scheduled Tasks | yes |
| `TowerCPUSaturated` | CPU > 80% for 30m | yes |
| `TowerCPUElevated` | CPU > 50% for 3h | no |
| `TowerBtrfsDeviceErrors` | any btrfs device error counter rises | yes |

These target the 2026-10 Plex compromise: a crypto miner (CPU) and a residential proxy (a flood of connections, with
no unusual bandwidth). Write-up: workspace `docs/machines/2026_10_20_plex_owner_token_transcoder_codec_injection.md`.

**Parity check:** monthly, on the 1st at local midnight. No alert has a window for it. Measured on 2026-11-01 (one
check): 6–8 disks read from 04:13 to 20:03 UTC, about 16h. From 00:00 UTC on the 1st to 12:00 UTC on the 2nd, host CPU
peaked at 38% on the 5m average and 19% on the 15m average, under the 80% and 50% thresholds, and no container's CPU
changed.

`TowerContainerCPUSustained` is the one that fits the real incident. The miner ran as short-lived processes using
1–2 cores between them and hopping between cores, far below every other CPU threshold. Container CPU time sums across
cores and includes exited processes, so the churn still shows up as a steady load. Idle containers sit near 0.001
cores. Process-creation rate (`node_forks_total`) was considered and rejected: Unraid itself creates 20–60
processes a second, which hides a miner restarting every few seconds.

## Mac mini (inference node)

`monitoring/manifests/mac-monitoring.yaml` scrapes the Mac mini's node_exporter (Homebrew, started at login; the Mac
auto-logs in) at `192.168.0.30:9100` as job `mac-node`, instance `mac-mini`. It's gpu-scheduler's first remote
inference node (LM Studio): setup in `ai/gpu-scheduler/docs/remote-worker-mac.md`. The Mac being unreachable is the
chart's `TargetDown` for `mac-node`, already mailed.

A launchd keepalive on the Mac restarts LM Studio's server within a minute and writes text-file metrics on each run:
`lmstudio_server_up` and `lmstudio_keepalive_last_run_timestamp_seconds`.

| Alert | Fires when | Mailed |
|---|---|---|
| `MacLMStudioServerDown` | `lmstudio_server_up == 0` for 10m: the keepalive can't start the server | yes (critical) |
| `MacLMStudioKeepaliveStale` | the keepalive hasn't run for 5m, held 10m: launchd stopped running it, or no one is logged in | yes (critical) |

## Ampere Altra (CPU box)

`monitoring/manifests/ampere-monitoring.yaml` scrapes the Altra (`192.168.0.13`, Ubuntu 24.04) as two jobs, instance
`ampere`: `ampere-node` (node_exporter, :9100) and `ampere-process` (process-exporter, :9256). Both are Ubuntu packages
under systemd. process-exporter ships with no groups. Its config is `monitoring/hosts/ampere/process-exporter.yml`,
installed to `/etc/prometheus/` on the box: every process grouped by executable name, and Python by script or module.
node_exporter's settings are `monitoring/hosts/ampere/prometheus-node-exporter.default`, installed as
`/etc/default/prometheus-node-exporter`: Ubuntu's build leaves `/mnt` out of the filesystem collector, and the data
volumes are at `/mnt/data1` and `/mnt/data2`.
The dashboard is "Ampere Altra (CPU box)" (generator `monitoring/dashboards/gen_ampere_node.py`).

**When it's off on purpose** (it is often switched off while the user is away), its alerts are muted with
Alertmanager silences, never in git (`docs/operating_standard.md` S1). Whether it's muted right now, and until when,
is in the live silences (S0), not here.

Host alerts beyond the chart's `TargetDown` (rule `ampere-alerts` in the same manifest): `AmpereDriveHot` and
`AmpereDriveMissing`, both waiting 10 minutes. The dashboard's State panel reads IDLE when
total busy CPU is under 0.5 cores (background measured 0.03 on 2026-11-10). It counts cores, not percent, because one
single-threaded job is under 1% of 128 cores but still about 1 core.

## Router (RB5009) — parked

`monitoring/manifests/router-monitoring.yaml` scrapes the router through mktxp (MikroTik API exporter) for the
signals the 2026-10 Plex compromise showed only at the router: connection-table pressure and CPU from packet
inspection.

| Alert | Fires when | Mailed |
|---|---|---|
| `RouterConnectionCountHigh` | `mktxp_ip_connections_total` > 2000 for 10m (a first guess; the one known normal value is 233) | yes (critical) |
| `RouterCPUSaturated` | `mktxp_system_cpu_load` > 80 for 15m | yes (critical) |

**Parked (`PARKED:` line, `replicas: 0`) until the router cutover.** The router is still bench-only on
192.168.88.1, which the cluster can't reach. mktxp crash-looped against the post-cutover address 192.168.0.1 and
alerted, so it was scaled to 0 on 2026-11-28 (user). With no pod there is no target and no alert. After cutover, set
`replicas: 1` and re-tune the connection threshold from a few weeks of real data.

## Telemetry pipeline (robo-services)

`monitoring/manifests/robo-pipeline-alerts.yaml`. The metrics are the services' own, sent through the OTel collector;
`robo_consumer_backlog{reader,topic}` is how far a reader is behind a topic's newest offset.

| Alert | Fires when | Mailed |
|---|---|---|
| `ArchiveWriterSilent` | no heartbeat from the archive writer for 10m, held 5m | yes (critical) |
| `ArchiveUploadFailing` | uploads to the bucket failing for 10m | yes (critical) |
| `ArchiveWriterBehind` | more than 100,000 records unarchived for 15m | yes (critical) |
| `ArchiveWriterStalled` | records waiting and none archived for 15m, held 15m | yes (critical) |
| `ArchiveRecordsLost` | Iggy deleted records before the writer read them | yes (critical) |
| `PipelineConsumerBehind` | another reader more than 50,000 messages behind for 20m | yes |

Not covered: kreceiver, Mosquitto and can-discovery export no metrics, so only their pods being down or
crashlooping alerts. Phone-to-server loss (a drive that never arrives) alerts nothing.

## Turned off

`kubeProxy`, `kubeScheduler`, `kubeControllerManager` and `kubeEtcd` monitoring are disabled: microk8s runs the
first three inside kubelite and uses dqlite instead of etcd, so their `*Down` alerts could never clear.

## Checking

```bash
kubectl -n monitoring port-forward svc/prometheus-kube-prometheus-alertmanager 9093   # UI: what fires, what was sent
kubectl -n monitoring logs alertmanager-prometheus-kube-prometheus-alertmanager-0 -c alertmanager | grep -i notify
```
