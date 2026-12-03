---
tags:
  - runbook
---

# Runbooks

Operational runbooks for diagnosing and recovering from known failure patterns on pvek8s.

| Runbook | Service | Description |
|---------|---------|-------------|
| [Calico CNI Unauthorized](calico-cni-unauthorized.md) | calico/cni | Pods stuck ContainerCreating — expired or wrong-SA calico-kubeconfig JWT causes Unauthorized on pod sandbox creation |
| [Calico Orphaned Pod Route](calico-orphaned-pod-route.md) | calico/networking | Healthy container CrashLoops — liveness probe fails with `connect: invalid argument` because the pod's host route is missing and traffic hits the IPAM blackhole route |
| [systemd PID 1 Segfault — Frozen Init](systemd-pid1-frozen-init.md) | systemd/microk8s | Node pings but nothing can start or restart — PID 1 caught SIGSEGV and froze, so `systemctl` hangs 25s on a dead D-Bus and kubelite is never restarted after it exits; recovery is sysrq sync/remount-ro/reboot, one node at a time |
| [Kubelet Silent Stall](kubelet-silent-stall.md) | microk8s | Node shows Ready but pods never schedule — eviction manager stall or pod watch goroutine stall |
| [Kubelet Volume Manager Stall](kubelet-volume-manager-stall.md) | microk8s/openebs | Pods stuck ContainerCreating with no iSCSI sessions — processorListener goroutine blocked after kine watch disruption |
| [Control-Plane Watch-Cache Freeze](control-plane-watch-cache-freeze.md) | microk8s | Zero pod creations / stalled reflectors — apiserver watch cache frozen by broken kine feed; RV=0 test; restart k8s-dqlite before kubelite |
| [KCM Stale terminatingReplicas](kcm-stale-terminating-replicas.md) | microk8s/kube-controller-manager | ReplicaSet refuses to create pods — KCM pod informer stale after kine disruption; terminatingReplicas stuck |
| [hal NFS Failure (Export Loss / Handle Invalidation / mountd Killed)](hal-nfs-export-failure.md) | hal/nfs | Three modes, split by `rpcinfo` + `showmount -e` + port 30000 — Mode 1: apps hang without erroring while every pod reports Ready, rpcbind/mountd dead and every cluster mount stale. Mode 2: RPC layer intact and apps look completely normal, but already-open descriptors are dead and SQLite writes fail silently for days. Mode 3: mountd OOM-killed while nfsd lives; mounts go stale ~25 min later and self-heal once NFS is restarted on hal |
| [ArgoCD App-of-Apps Temporary Override](argocd-app-of-apps-temporary-override.md) | argocd | Live patch reverted within seconds — pausing child or parent `selfHeal` is not enough; turn off parent automated sync, then child selfHeal, patch, delete a never-Ready StatefulSet pod, restore |
| [Jiva CSI Mount Proliferation](jiva-csi-mount-proliferation.md) | openebs-jiva-csi | Duplicate bind mounts accumulate per kubelite restart, causing findmnt/Ansible hangs |
| [Jiva CSI Stale Node Attachment](jiva-csi-stale-node-attachment.md) | openebs-jiva-csi | Three modes — Mode 1: single pod force-deleted and rescheduled to a different node, leaving a stale nodeID label, mountInfo and iSCSI session. Mode 2: after a multi-node reboot, returning every node to Ready re-arms the guard against attachments that no longer exist; clear the labels only. Mode 3: the driver returns success from NodeUnpublishVolume without unmounting during an ordinary rolling update, so kubelet loops on UnmountDevice forever; one plain umount, auto-remediated since 2026-09-12, and Mode 1's cleanup would make it worse |
| [Jiva Volume ext4 Corruption](jiva-volume-ext4-corruption.md) | openebs-jiva-csi | Volume will not mount (`fsck` refuses a dirty journal) or mounts while flagged `clean with errors` and the app reports `disk I/O error` — repair with e2fsck, then rebuild damaged SQLite with `.recover` |
| [Jiva-ctrl Eviction → iSCSI → EXT4 Read-Only](jiva-ctrl-eviction-iscsi-ro-filesystem.md) | openebs-jiva-csi | Pod filesystem goes read-only after jiva-ctrl pod evicted, dropping iSCSI session and triggering EXT4 journal abort |
| [Safe Node Restart (jiva-ctrl hosted)](jiva-ctrl-node-rolling-restart.md) | openebs-jiva-csi | Emptying and rebooting a node that hosts jiva-ctrl pods — why moving a controller under a live consumer is a gamble, the stop-first procedure (one volume at a time), `k8s-reboot.yml` flags for a Proxmox power-cycle, and post-reboot checks including containerd name-reservation on DaemonSets |
| [Jiva Controller Replica-Registration Wedge](jiva-ctrl-replica-registration-wedge.md) | openebs-jiva | Moved controller crash-loops and `/v1/replicas` hangs while `/v1/volumes` answers — a zombie replica in a stale containerd sandbox holds the replication-factor slot; cordon, delete the wedged replica, delete the controller |
| [Jiva Controller Endpoint Deadlock](jiva-ctrl-endpoint-deadlock.md) | openebs-jiva/kcm | Replica CrashLoopBackOff with controller endpoints stuck in `notReadyAddresses` — CM write failure creates self-sustaining deadlock; fix by restarting k8s-dqlite (follower then leader) |
| [Jiva Replica Corrupt Snapshot Chain](jiva-replica-corrupt-snapshot-chain.md) | openebs-jiva | Single replica CrashLoopBackOff with `link ... volume-snap-NNN.img: no such file` — broken on-disk snapshot chain; wipe backing dir and resync from healthy peers |
| [dqlite Write Contention](dqlite-write-contention.md) | microk8s/dqlite | `database is locked (try:500)` under kubelite restart storms — prevention, recovery, phantom RS fix |
| [dqlite Datastore Vacuum](dqlite-datastore-vacuum.md) | microk8s/dqlite | Freelist bloat makes every raft snapshot a 200MB+ fsync burst feeding lock storms — full export/rebuild/rejoin procedure; `dbctl backup` silently broken on 1.35 |
| [k8s Upgrade Post-Upgrade Validation](k8s-upgrade-validation.md) | microk8s | Post-rolling-upgrade checks for stale EndpointSlice IPs and stale Calico IPAM blocks that silently cause service disruptions |
| [Rolling Kernel Reboot of pvek8s](k8s-rolling-reboot.md) | microk8s | Nagios `reboot-required` on all nodes — leader-aware node order, ArgoCD deny window, gates between nodes (dqlite quiet, Jiva 3/3 RW, no stuck Pending), post-reboot sandbox loop fix; links the Jiva stop-first procedure |
| [macro CPU Over-Temperature](macro-cpu-overtemperature.md) | monitoring (macro) | Nagios `Check system temperature` WARNING/CRITICAL, usually overnight and flapping (notifications suppressed) — confirm the load with SAR, turn off Plex analysis tasks; `nice`/`ionice` do not help |
| [Security Scanning: Probe Failure](security-scanning-probe-failure.md) | security-scanning | Start here when several security SLOs burn or the probe says `input unreadable` — service down, series not shipped, rejected credential, or an unreadable dependency; includes re-seeding detection state |
| [Security Scanning: Feeds Stale](security-scanning-feeds-stale.md) | security-scanning/dependency-track | No new NVD or GHSA entries arriving — mirror failing, outbound access, or upstream stopped |
| [Security Scanning: SBOM Coverage Stale](security-scanning-coverage-stale.md) | security-scanning/sbom | Three modes by project type: server SBOMs (AWX), cluster image SBOMs (CronJob), Docker host container SBOMs |
| [Security Scanning: New Finding Has No Issue](security-scanning-detection-overdue.md) | security-scanning/n8n | Four modes read from the n8n queue: notification lost, queue not draining, finding refused, deliberately not filed |
| [Security Scanning: Finding Issues Not Triaged](security-scanning-triage-overdue.md) | security-scanning/sre-harness | Gateway down or source disabled, daily session limit used, or triage gave up |

## Scripts

| Script | When to use | Description |
|--------|-------------|-------------|
| [pvek8s-outage-recovery.sh](pvek8s-outage-recovery.sh) | Post-power-outage or full-cluster restart | 10-phase recovery: cordon k8s03, jiva CSI cleanup, orphaned shim kill, dqlite+kubelite restart on k8s03 and k8s01, stuck pod sweep, CoreDNS fix, OpenEBS reset, uncordon |
