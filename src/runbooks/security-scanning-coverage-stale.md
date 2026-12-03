---
tags:
  - runbook
  - security-scanning
  - dependency-track
  - sbom
---

# Security Scanning: SBOM Coverage Stale

**Service:** security-scanning
**First observed:** not yet seen as an SLO burn; written with the service
**Work:** [pgmac-net/homelabia#296](https://github.com/pgmac-net/homelabia/issues/296), [#434](https://github.com/pgmac-net/homelabia/issues/434)

If the probe journal says `input unreadable`, use the [probe runbook](security-scanning-probe-failure.md) instead.

---

## Symptom

The `security-scanning-coverage` SLO burns: one or more `probe_success{target="security-coverage"}` series are 0. The journal names the projects:

```bash
ssh macro 'journalctl --user -u sre-security-probe --since "-1h" --no-pager | grep coverage'
# → coverage failed: <project>: BOM ...h old (max ...h)
```

## Three Distinct Root Causes

All three look the same on the graph. Sort them by what kind of project the journal names: a server, an image running in the cluster, or a container on a Docker host (tagged `host:` in Dependency-Track). The age limit differs between servers and images.

---

## Failure Mode 1 — Server SBOMs

### When it occurs

The scheduled run of `server-sbom.yml` in AWX (`awx.int.pgmac.net`) failed, or skipped a host. The play continues past unreachable hosts, so one server can go stale while the job looks mostly fine.

### Detection

In AWX, open the latest job for the template and look for `unreachable` or failed hosts.

### Recovery

Fix the host (SSH, disk space, the `trivy` package), then relaunch the job in AWX. The GitHub workflow runs the same playbook:

```bash
gh workflow run sbom-servers.yml --repo pgmac-net/ansible
```

### Verification

The project's last BOM import in Dependency-Track is today, and its series returns to 1.

---

## Failure Mode 2 — Cluster image SBOMs

### When it occurs

The `sbom-scanner` CronJob stopped, failed, or could not scan some images. It re-uploads an unchanged image only periodically, so staleness appears days after the CronJob stops.

### Detection

```bash
kubectl --context pvek8s -n ci get cronjob sbom-scanner
kubectl --context pvek8s -n ci get jobs | grep sbom-scanner
kubectl --context pvek8s -n ci logs job/<latest-sbom-scanner-job> | grep -iE 'fail|error|skip' | tail -20
```

`SUSPEND` should be `False` and the last job `Complete`.

### Recovery

Fix the cause shown in the log, then run it by hand. This uploads BOMs and regenerates the CVE summary issues, as the scheduled run does:

```bash
kubectl --context pvek8s -n ci create job --from=cronjob/sbom-scanner sbom-scanner-manual
kubectl --context pvek8s -n ci logs -f job/sbom-scanner-manual
```

An image that cannot be pulled (a removed tag, a registry problem) fails on its own and leaves the rest of the run intact.

### Verification

The job completes and the listed projects have a new BOM.

---

## Failure Mode 3 — Docker host container SBOMs

### When it occurs

Containers on a Docker host are covered by `container-sbom.yml` in the ansible repo. The nightly server SBOM run imports it, so a stale container project means that run's container play failed or did not run (see [pgmac-net/homelabia#435](https://github.com/pgmac-net/homelabia/issues/435)).

### Detection

The failing projects are tagged `host:<hostname>` in Dependency-Track.

In AWX, open the latest run of the server SBOM job and check that the container play ran and did not fail. If it was skipped, check that the inventory includes the `docker_hosts` group and that the project synced from `master`.

### Recovery

```bash
ansible-playbook -i inventory/hosts.ini server-sbom.yml   # runs the container play too
# Or only the containers:
ansible-playbook -i inventory/hosts.ini container-sbom.yml
```

### Verification

Every `host:` project shows a new BOM import.

---

## Quick Reference

| Signal | Mode 1 (server) | Mode 2 (cluster image) | Mode 3 (host container) |
|---|---|---|---|
| Project | a server | an image, tagged `namespace:` | an image, tagged `host:` |
| Uploaded by | AWX `server-sbom.yml` | `ci/sbom-scanner` CronJob | `container-sbom.yml` |
| Fix | Relaunch the job | Run the CronJob | Run the playbook |
| Data at risk? | No | No | No |

---

## Post-Incident Checks

A service that was removed on purpose leaves its project behind. If the project is no longer running anywhere, deactivate it in Dependency-Track instead of refreshing it.

---

## References

- Related: [Probe failure](security-scanning-probe-failure.md)

The recovery commands in this runbook that change something have not yet been exercised in a real failure.
