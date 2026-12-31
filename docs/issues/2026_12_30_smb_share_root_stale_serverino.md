# The Tower share's mount root went stale on the nodes each time Tower changed the root's inode number; both volumes now mount with `noserverino`

**Date:** 2026-12-30
**Component:** the two SMB CSI volumes of Tower's `Share` (PV `tower-share`, web-workflows chart; PV
`gpu-scheduler-transcode-share`, gpu-scheduler chart); the kernel CIFS client on the nodes
**Severity:** Low for the workloads: files under the root stayed readable and writable. High as noise: 13
`CSIVolumeStatsFailing` incidents from 2026-12-06 to 2026-12-30 (11 events), 4 of them on 2026-12-30, and every
restart approved to clear one stopped a pod that was working.
**Status:** Fixed. `noserverino` applied to both volumes 2026-12-30 17:48 UTC. Confirmed 2026-12-31: Tower changed
the root's number once since, and neither node had a failed volume-stats call ("Confirmed", below).

---

## Observed symptom

- `CSIVolumeStatsFailing` for `private/web-workflows-worker` on k8s-main and `gpu-scheduler/gpu-scheduler-transcode`
  on daniel-ainode1. The SMB CSI node plugin's log: `lstat …/volumes/kubernetes.io~csi/<pv>/mount: stale file handle`.
- Both Deployments were restarted at 16:40 UTC (approved in incident-operator) and their nodes mounted afresh
  (`NodeUnstageVolume`, `NodeStageVolume` in the plugin logs). The first failed stat after that: 17:03:33 on k8s-main,
  17:04:00 on daniel-ainode1. Two nodes, the same minute, 22 minutes after a fresh mount.
- Inside both pods at 17:30: `stat` and `ls` of the share root fail with `Stale file handle`. On k8s-main a subfolder
  could be stat'ed and a file created and deleted in it. Neither workload's log had a stale error in the 2 hours before.
- The same share stays mounted for days on a laptop and on Windows without errors (user). The laptop's mount is gvfs
  (`gio mount -l`), not the kernel client.

---

## Root cause

### With `serverino`, the kernel compares the server's inode number for the mount root with the one it cached

- Both mounts had `serverino` in `/proc/mounts`. It is the kernel's default; neither PV named it.
- The root as both nodes had it cached: `648799823467453537` (`0x0901 0000 801d1c61`). Read as the `..` entry of a
  subfolder with `getdents64`, because `stat` of the root fails.
- The root as Tower reported it at 17:35: `621778223822766238` (`0x08a1 0000 1007809e`). Read from the laptop with
  `gio info -a unix::inode`. gvfs and the nodes gave the same numbers for four subfolders, so the two are comparable.
- `fs/smb/client/inode.c`, read at v6.8 (k8s-main runs 6.8.0), `update_inode_info`:
  ```c
  if (unlikely((cifs_sb->mnt_cifs_flags & CIFS_MOUNT_SERVER_INUM) &&
               CIFS_I(*inode)->uniqueid != fattr->cf_uniqueid)) {
          CIFS_I(*inode)->time = 0; /* force reval */
          return -ESTALE;
  }
  ```
  `cifs_revalidate_dentry_attr` retries only on `-EAGAIN`, so the error goes to the caller. Without the flag,
  `cifs_set_fattr_ino` gives the attributes the inode's own number and the comparison cannot fail.
- daniel-ainode1 runs 7.0.0. Its source was not read; the behaviour there was the same.
- Seen on the same mount: a subfolder whose number changed was read again under its new number, while the root stayed
  stale until unmounted. Why the root is not looked up again was not read in the source.

### The number follows which disk's copy of a folder Tower reports

- The top 16 bits of the numbers differ by folder: `0x0901`, `0x0902`, `0x0903`, `0x0904`, `0x08a1`.
- One folder's number moved from `0x0904…` to `0x08a1…` across the creation and deletion of one file in it (the write
  test above).
- ⚠ unverified: that these bits are device numbers (major 9 the array disks, 8:161 a pool partition) and that Unraid's
  user-share layer reports the first copy of a folder it finds. Nothing on Tower was read; there is no access to it
  from the workspace.
- ⚠ unverified: what changes the root's number.
  - For: 4 of the 11 events were alerted at 08:48 to 08:59 UTC, which suggests a scheduled job on Tower. On 2026-12-05
    and 2026-12-29 the first failed stat came 5 to 10 minutes after the root's mtime changed (a top-level entry added).
  - Against: the two events of 2026-12-30 left the root's mtime at 2026-12-29 02:50:19.
  - 2026-12-31: the number went back to `648799823467453537`, its value before 2026-12-30 17:03, and the root's mtime
    was still 2026-12-29 02:50:19. So it alternates between at least two values and does not follow the root's mtime.
    The change fell between 2026-12-30 23:33 and 2026-12-31 14:38 UTC, a window that contains the 08:48 to 08:59 slot.
  - Check: on Tower, `stat` the share folder on the user share and on each disk and pool, before and after a mover run.

### The restart clears it and does not last

| Restarted (UTC) | Stale again | After |
|---|---|---|
| 2026-12-28 22:05 | 2026-12-29 about 03:00 | 5 h |
| 2026-12-29 04:01 | 2026-12-30 about 09:35 | 29.5 h |
| 2026-12-30 16:40 | 2026-12-30 17:03 | 22 min |

Before 2026-12-28 no restart was approved; incident 741 stayed firing from 2026-12-18 to 2026-12-28.

---

## Troubleshooting steps taken

1. **Prometheus, 10 days** (its retention): `ALERTS{alertname="CSIVolumeStatsFailing"}` and kubelet's failed
   `NodeGetVolumeStats` count per node. A series that starts at the left edge of the window is the edge, not an onset.
2. **incident-operator's database** (read-only): the 13 incidents and the restart runs, for the dates before the window.
3. **SMB CSI node logs** on both nodes: the restage at 16:40 and the first stale stat at 17:03.
4. **Inside both pods:** `stat`, `ls`, a write, `/proc/mounts`, and `getdents64` on a subfolder for the cached root.
5. **From the laptop:** `findmnt -t cifs` (nothing), `gio mount -l` (gvfs), `gio info` for the server's numbers.
6. **Kernel source** for the check.
7. **`kubectl patch pv … --dry-run=server`:** both existing PVs accept a changed `mountOptions`.

---

## Fix

### `noserverino` in both PVs' `mountOptions`, then one restart of each Deployment

- gpu-scheduler `helm/gpu-scheduler/templates/transcode.yaml` (`3bcbffc`), synced by Argo; then
  `kubectl -n gpu-scheduler rollout restart deployment/gpu-scheduler-transcode`.
- web-workflows `helm/web-workflows/values.yaml` (`storage.towerShare.mountOptions`), rendered to
  `k8s/web-workflows.yaml`. Only the PV object of that file was applied (its `k8s/README.md` says why); then
  `kubectl -n private rollout restart deployment/web-workflows-worker`.
- Verified at 17:48 to 17:50 UTC:
  - both plugin logs show `mount -t cifs -o …,noserverino,…`;
  - neither pod has `serverino` in `/proc/mounts`;
  - `stat` and `ls` of the root work in both pods, and inode numbers are now the client's own (4402 and 5 for the root).
- Cost: inode numbers are made by the client. Hard links show as separate files, and a number is not kept across
  remounts. ⚠ not checked: whether either workload compares inode numbers.

### Not changed

- `CSIVolumeStatsFailing` and incident-operator's `csi-stale-mount` runbook stay: a mount can go stale for other
  reasons, and the restart is still what clears one.
- A new PV of this share needs the option too. Nothing sets it for the driver as a whole: both PVs are static and
  carry their own `mountOptions`.

### Confirmed 2026-12-31: Tower changed the root's number and neither node went stale

- Tower's number for the root, read from the laptop: `621778223822766238` at the remount (2026-12-30 17:49 UTC) and
  at 23:33 UTC; `648799823467453537` at 2026-12-31 14:38:57 UTC.
- When it changed: between 2026-12-30 23:33 and 2026-12-31 14:38 UTC. A watcher on the laptop read the number every
  5 minutes but logged only the change, and the laptop slept from 06:49 to 14:37 UTC; if its readings before the
  sleep succeeded, the change came after about 06:44 UTC.
- Both mounts were the ones made at the remount: the same two pods (started 17:47:50 and 17:48:57, no restarts), and
  neither plugin log has a line after its `NodePublishVolume` of that minute.
- From 2026-12-30 17:55 to 2026-12-31 14:40 UTC (1,245 minutes): 0 failed `NodeGetVolumeStats` calls on k8s-main and
  on daniel-ainode1 (4,412 and 13,910 succeeded); `CSIVolumeStatsFailing` never pending or firing;
  `kubelet_volume_stats_capacity_bytes` has every sample for both claims (2,490 each).
- At 14:40 UTC the root at the kubelet's path (`…/volumes/kubernetes.io~csi/<pv>/mount`, the path whose `lstat` failed
  before) lists 59 entries on both nodes, under the client's own numbers, unchanged since the remount (4402 and 5).
- What this covers: one change of the number. Before the fix, a change of this number had both nodes stale within the
  same minute.

## Files changed

- `ai/gpu-scheduler`: `helm/gpu-scheduler/templates/transcode.yaml`.
- web-workflows (private): `helm/web-workflows/values.yaml`, `k8s/web-workflows.yaml`, `k8s/README.md`, and a pointer in its
  2026-12-05 issue doc. Committed 2026-12-30 as `71eded3`, under a message about a different project: the four files
  were left staged in the shared checkout and went in with another session's commit. That repo's log messages do not
  name this change; `git log -S noserverino -- web-workflows` finds it.
- `infra/docs/notes/stale-smb-csi-stage-mount-roll-the-pods-off-the-node-don-t-b.md`: the cause and the fix's status.
