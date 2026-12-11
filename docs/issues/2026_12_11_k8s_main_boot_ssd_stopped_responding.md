# k8s-main's boot SSD stopped answering: the node hung, and prod pgvector was stranded on it

**Date:** 2026-12-11 (event at 15:11:45 UTC / 10:11:45 EST; found ~16:00 UTC when SSH to k8s-main failed)  
**Component:** k8s-main host: boot SSD (generic "SATA SSD", firmware SBFM6E.5, 512 GB) or its SATA path  
**Severity:** High. k8s-main was out of service. `postgres-pgvector-0` stayed bound to the dead node, so photo-dump
and the other pgvector clients were down from ~15:13 to ~17:47 UTC (about 2 h 35 min). The control plane was
unaffected.

**Status:** MITIGATED 2026-12-11 17:45 UTC. k8s-main is back on the same SSD, after a cold boot, with a new SATA
cable on SATA port 4. The cause is not confirmed, because all three things changed at once. The candidates are an
SSD controller freeze or the old port or cable.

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
| ~16:30–17:10 | SSD tested on the WSL desktop over USB (below) | this investigation |
| 17:44:59 | Cold boot: same SSD, new SATA cable, SATA port 4 (added to the BIOS startup sequence). `ata4` link up at 6.0 Gbps; no ata, I/O or ext4 errors in the boot's kernel log. Networking took its usual 2 minutes | `journalctl -k -b`, user |
| ~17:47 | Node Ready, dqlite standby again. `postgres-pgvector-0` and `nordvpn-proxy-3` Running on k8s-main; the photo-dump API serving again. Nothing cluster-wide stuck | kubectl, API logs |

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

**What would settle it now:** a recurrence. A freeze on SATA port 4 with the new cable convicts the SSD. In that
case, replace it by cloning the old drive to a new SSD (no rebuild needed). If it never recurs, that doesn't say
which of the three changes fixed it.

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
- **The Lenovo BIOS only boots from SATA ports listed in its startup sequence.** Moving the SSD to port 4 meant
  adding port 4 there. Machine facts: `docs/machines/README.md` → k8s-main, in the workspace root.
- **The reboot activated a pending kernel** (`6.8.0-111` → `6.8.0-155`). k8s-main now runs a newer kernel than the
  other nodes. Keep that in mind if something new shows up on it.

## Fix

1. Confirmed the box was off before treating the stranded pods as safe to move. In the end they were not
   force-deleted: kubelet released them when the node came back.
2. Salvaged the host config read-only from the SSD over USB, to a private folder outside any repo.
3. Cold boot with a new SATA cable on SATA port 4. Node, pods and disk metrics were healthy afterwards
   (node-exporter up, `node_disk_io_now` 0, writes completing).

No rebuild, and no `remove-node`: k8s-main rejoined as the dqlite standby with its own state.

**If it recurs:** check `node_disk_io_now{instance="192.168.0.35:9100"}`. If requests sit in flight with zero
completions, the disk stopped answering again. Power the box off fully, then replace the SSD.
