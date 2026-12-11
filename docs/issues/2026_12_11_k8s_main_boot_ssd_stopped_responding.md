# k8s-main's boot SSD stopped answering: the node hung, and prod pgvector was stranded on it

**Date:** 2026-12-11 (event at 15:11:45 UTC / 10:11:45 EST; found ~16:00 UTC when SSH to k8s-main failed)  
**Component:** k8s-main host: boot SSD (generic "SATA SSD", firmware SBFM6E.5, 512 GB) or its SATA path  
**Severity:** High. k8s-main was out of service. `postgres-pgvector-0` stayed bound to the dead node, so photo-dump
and the other pgvector clients were down until the pod was released. The control plane was unaffected.

**Status:** OPEN. Cause not settled: the SSD froze, or something in k8s-main's SATA path failed (port, cable or power).
The SSD tests clean on another machine. The SMART long self-test was interrupted, so it is inconclusive.

---

## Observed symptom

- `ssh k8s-main` → `kex_exchange_identification: read: Connection reset by peer`, 13 ms after connecting. The same
  happened from k8s-worker1 and k8s-ainode; the other three nodes accepted SSH normally.
- k8s-main still answered ping. 9100 (node-exporter), 10250 (kubelet) and 16443 (apiserver) refused connections.
  25000 (cluster-agent) was open at ~15:59 UTC and refused by ~16:01.
- The node was `NotReady`: "Kubelet stopped posting node status", with the last full status at 15:11:01 UTC.
- The local console showed this every ~5 s, with SQUASHFS read errors between:
  `I/O error, dev sda, sector 945990224 op 0x0:(READ) flags 0x3000 phys_seg 1 prio class 2`

## Timeline (UTC)

| Time | Event | Source |
|---|---|---|
| 15:10:54 | Last line written to k8s-main's syslog (routine kubelite gRPC warning) | syslog on the SSD |
| 15:11:45 | sda in-flight I/Os 0 → 25, then 31 and held; completed writes → 0; busy → 100% (dm-0 the same) | node_exporter in Prometheus |
| ~15:13:30 | kubelet, apiserver and node-exporter scrapes on 192.168.0.35 stop succeeding | Prometheus `up` |
| 15:13:54 | Node conditions → Unknown | `kubectl describe node` |
| ~16:00 | SSH failure reported, investigation starts | — |
| later | Warm reboot from the console; the box did not come back. It was then powered off | user |

Before the event, node_exporter showed nothing building up: 21.8 GB memory available, 0.115 GB swap, no OOM kills,
373 GB free on `/`, `/` not read-only, load < 2. There were no disk or ata errors in kern.log or syslog going back
to 2026-11-13. The node had been up since 2026-05-09.

## Investigation of the SSD on another machine

The SSD was connected to the WSL desktop over a USB-SATA adapter and attached to WSL with usbipd. Every block device
on it was set read-only, and `/` was mounted `ro,noload`:

- **SMART** (`smartctl -x -d sat`):
  - 0 "Reported Uncorrectable Errors"
  - extended error log "No Errors Logged"
  - 0 interface CRC errors
  - 2% endurance used, 16,881 power-on hours, 22 power cycles
- **Sector 945990224 reads fine** there (`dd iflag=direct`).
- It maps to ext4 block 117448778 of `ubuntu-lv`. On the unreplayed filesystem, no inode owns that block, so which
  squashfs (snap) it belonged to is unknown.
- **The filesystem mounts**, and the host config copied off without a read error.
- **SMART long self-test** (16:38–17:10 UTC): `Interrupted (host reset)`, 00% remaining, no LBA of first error.
  Hardware resets went 65 → 67 during it. The WSL kernel logged no timeout, abort, reset or I/O error on `sde` over
  the whole run, and the drive answered `smartctl` afterwards. The reset most likely came from the USB adapter or the
  usbip layer while the link sat idle. ⚠ unverified. The run is inconclusive: no error found, but not a completed
  pass.

The drive has never reported a media error, so the console errors were probably not "this sector is unreadable".
⚠ unverified, the likelier reading: the drive (or its link) stopped responding, and the kernel failed queued reads
itself. The single sector recurs because one process kept retrying the same squashfs read.

## Root cause

Not settled. Two candidates:

1. **The SSD controller froze.** Evidence for: a generic no-name drive. The recovery attempt was a *warm* reboot,
   which does not cut SATA power, so a frozen controller can stay frozen through it. Against: none yet.
2. **k8s-main's SATA port, cable or power to the drive.** Evidence for: the drive works on another machine.
   Against: 0 interface CRC errors (a bad data cable usually shows CRC errors).

**Check that settles it:** a cold boot of k8s-main with this SSD on a different SATA port and cable, then watch it.
A freeze on a new port and cable convicts the SSD. k8s-main failing to see a drive that works elsewhere, on two
ports, points at k8s-main's controller or power.

## Impact

- 39 pods were bound to k8s-main. Deployments recreated theirs on the other nodes.
- Three pods could not move by themselves:
  - `postgres/postgres-pgvector-0` (StatefulSet). The photo-dump API's replacement went into CrashLoopBackOff with
    `connection to server at "postgres-pgvector.postgres.svc.cluster.local" ... failed: Connection refused`.
  - `vpn/nordvpn-proxy-3` (StatefulSet; one of the four proxies in the `vpn` ProxyPool)
  - `robo-services/track-position-taskmanager-1-2` (Flink taskmanager)
- **Control plane:** unaffected. The dqlite voters are 192.168.0.36/.37/.38, and k8s-main was the standby. The
  apiserver kept answering on all three survivors.
- **Load balancer:** the MetalLB IPs failed over, and the public ingress kept serving.
- **Prometheus** runs on k8s-worker1, so k8s-main's metrics up to the failure survived.

## Gotchas found on the way

- **k8s-main logs in UTC** (`+00:00` in syslog), so grep syslog windows in UTC.
- **A warm reboot is not a power cycle for a SATA SSD.** Power off fully before concluding a drive is dead.
- **Don't force-delete a stranded StatefulSet pod whose volume is on NFS (pgvector) while its node might still be
  running.** A hung node can still run the old Postgres and write to the same data directory. Wait until the box is
  confirmed off.
- **The local kubeconfig on the WSL desktop pointed at 192.168.0.35:16443**, so it died with k8s-main.

## Fix

Pending: the stranded pods, the cause, and getting k8s-main back (same SSD on another port, or a rebuild).
