# A core22 snap refresh made microk8s on k8s-main restart itself: every pod on the node restarted, prod pgvector included

**Date:** 2026-12-08 (event at 06:55 UTC; found 13:45 UTC while checking a photo-dump release)  
**Component:** k8s-main host: snapd auto-refresh, microk8s `apiservice-kicker` (microk8s v1.35.6, snap rev 9072)  
**Severity:** Medium: about a minute of disruption for everything on k8s-main, including `postgres-pgvector-0`
(photo-dump, gpu-scheduler). The DB recovered by itself, with no data lost. It can recur whenever a base snap
refreshes. Nothing has been changed yet.

---

## Observed symptom

- `postgres-pgvector-0` showed `restartCount: 1`, started 06:56:15 UTC, with an empty `lastState`.
  Postgres logged "database system was not properly shut down; automatic recovery in progress" and was ready at
  06:56:19.
- The photo-dump API's face-grouping thread failed once at 06:55:36 with "server closed the connection
  unexpectedly". It recovered on its next pass.
- About 48 pods on k8s-main restarted between 06:55:49 and 06:56:36, in every namespace (argocd, authentik,
  cert-manager, traefik, calico-node, gyopart, scrape-stack, ...).
- The node's `Ready` condition changed at 06:55:57.
- No other node was affected.
- The node did not reboot: `node_boot_time_seconds` for 192.168.0.35 is still 2026-05-09.

## Root cause

k8s-main's journal for that minute (`journalctl --utc`):

```
06:55:06 snapd: cannot refresh: snap has no updates available: "core18", "core20", "lxd", "microk8s", "snapd"
06:55:10 systemd: Mounted snap-core22-3177.mount - Mount unit for core22, revision 3177.
06:55:11 microk8s.daemon-apiserver-kicker: /snap/microk8s/9072/bin/hostname: cannot execute: required file not found
         (and the same for sed, grep, head, cut, gawk, cp, mkdir)
06:55:11 microk8s.daemon-apiserver-kicker: cert change detected. Restarting the cluster-agent
06:55:12 systemd: Stopping snap.microk8s.daemon-kubelite.service
06:55:37 systemd: Stopped snap.microk8s.daemon-containerd.service
06:55:40 systemd: Started snap.microk8s.daemon-containerd.service / daemon-kubelite.service
```

What happened, in order:

1. snapd's scheduled refresh moved core22, microk8s's base snap, to revision 3177. On k8s-main,
   `/snap/core22/current -> 3177` is dated 06:55:12.
2. The `apiservice-kicker` loop ran its certificate check while core22 was being swapped.
3. Every helper command the check runs failed with "required file not found".
4. The check reported a change: `manage_certs` returned `1` (in `/snap/microk8s/current/apiservice-kicker`).
5. The kicker restarted the cluster-agent and reconfigured the API server. That restarted kubelite and containerd.
6. When containerd restarts, every container on the node is restarted.
7. Postgres was killed without a clean shutdown. That is safe for postgres, but every open connection broke.

The certificate change was a false alarm. `server.crt`, `front-proxy-client.crt` and `csr.conf` on k8s-main are
still dated 2026-05-09, with their full list of names.

**It depends on timing**: k8s-worker2 took the same core22 revision 3177 on 2026-12-03 at 20:43 UTC. Its journal
from 20:40 to 20:50 shows no "cannot execute", no "cert change" and no microk8s restart. ⚠ unverified: the race is
the kicker's check landing inside the remount window. The journal shows the two events in order, but they have not
been reproduced together.

## Knock-on effects (found 13:50-14:25 UTC)

Everything else on k8s-main came back by itself. These two didn't:

- **Iggy (`pub-sub/iggy`, `apache/iggy:0.8.0`) crash-loops from its first restart, 06:56:16:**
  - Error: "Failed to load segments for stream: 1, topic: 0, partition: 0: Cannot read partitions directories".
  - Its state log (last written 2026-11-28 20:48) lists that partition, but `streams/1/topics/0/` doesn't exist
    on its volume. Stream 1's `topics/` directory changed at 20:57 that day.
  - Streams 1 and 2 are `bench-decode-*` streams from the 2026-11-28 decode benchmark.
  - Iggy had been running since 2026-11-28 20:17, so 06:55 was the first restart to replay the mismatch.
  - In `core/server/src/bootstrap.rs` (`collect_log_files`, at the image's commit `f4222f09`), a missing
    partition directory is fatal, and an empty one gets a fresh segment.
  - Stream 0 (`can-pub-sub-probe`, all telemetry, about 99 GB) loads fine on every attempt.
  - Fixed at 14:26 UTC. An empty directory was created for that partition and Iggy was restarted. A second restart at
    14:29 proved it starts again.
  - The bench streams could not be removed: a stream delete on this Iggy fails halfway on NFS and recreates the
    trap. Details are in robo-services `docs/issues/2026_12_08_iggy_crashloop_deleted_streams_left_on_state_log.md`.
  - Flink jobs back to RUNNING by 14:33, and the Iggy alerts cleared.
- **web-workflows worker stuck in ContainerCreating:**
  - Error: "MountVolume.MountDevice failed for volume "tower-share" : ... mkdir .../smb.csi.k8s.io/<hash>/globalmount:
    file exists".
  - The CIFS mount was still listed in `/proc/mounts` but was dead after the restart. That is a different failure
    from the 2026-12-05 stale mount: there, staging still worked.
  - Fixed at 14:19 UTC:
    1. The user ran `sudo umount -l <globalmount>` on k8s-main, and the kubelet re-staged it.
    2. The pod's own mounts were still stale ("stale NFS file handle", "failed to prepare subPath"), so the
       Deployment (Recreate) got `kubectl rollout restart`, as in the 2026-12-05 note.
  - The new pod came up 3/3 on k8s-worker1, and k8s-main kept no leftover mounts of the old pod.

## Current exposure

- Base-snap refreshes on all nodes are still automatic (`snap refresh --time` on k8s-main: `timer: 00:00~24:00/4`).
- k8s-worker1 is still on core22 3129, so it will take 3177 at one of its next refresh windows.
- daniel-ainode1 was not checked: SSH refused its host key.

## Fix options (none applied; the user's call)

- `sudo snap refresh --hold core22 microk8s` on each node, then refresh by hand in a quiet window, one node at a
  time.
- Narrow the refresh window with `sudo snap set system refresh.timer=...` to a time when nobody uses the apps.
  This doesn't remove the restart, only moves it.

## Also seen

- k8s-main's API server certificates (`server.crt`, `front-proxy-client.crt`) expire on **2027-05-09**.

## Related

- [2026_05_27_microk8s_main_node_runtime_failure.md](2026_05_27_microk8s_main_node_runtime_failure.md) is a
  different k8s-main failure (containerd hangs and pods stay in ContainerCreating). The fix there was
  `microk8s stop && microk8s start`.
