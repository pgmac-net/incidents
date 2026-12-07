---
tags:
  - runbook
  - security-scanning
  - dependency-track
---

# Security Scanning: Vulnerability Feeds Stale

**Service:** security-scanning (Dependency-Track, `ci` namespace on pvek8s)
**First observed:** not yet seen in production; written with the service
**Work:** [pgmac-net/homelabia#296](https://github.com/pgmac-net/homelabia/issues/296), [#434](https://github.com/pgmac-net/homelabia/issues/434)

If the probe journal says `input unreadable`, use the [probe runbook](security-scanning-probe-failure.md) instead.

---

## Symptom

The `security-scanning-feeds` SLO burns: `probe_success{target="security-feed-nvd"}` or `{target="security-feed-ghsa"}` is 0. The journal names the source:

```bash
ssh macro 'journalctl --user -u sre-security-probe --since "-1h" --no-pager | grep feed'
# → feed-nvd failed: nvd: newest published ...h ago (max ...h)
# → feed-ghsa failed: ghsa: DT is ...h behind upstream (newest in DT ..., upstream ...; max ...h)
```

---

## Root Cause

A read-only key cannot see mirror times, so the probe uses proxies. **NVD:** the age of the newest NVD vulnerability Dependency-Track holds (NVD publishes every day). **GHSA:** how far Dependency-Track's newest GitHub advisory is behind the newest reviewed advisory GitHub lists. GitHub publishes advisories on weekdays, so a quiet weekend at GitHub is not a failure: the check compares with GitHub, not with the clock.

It fails when Dependency-Track's mirror of that source stopped working (the mirror task failing, no outbound network access, an expired source credential), or, for NVD, when NVD itself stopped publishing. A `ghsa` failure that says `input unreadable` or `GitHub unreadable` means the probe could not read GitHub, not that the mirror is behind: see the [probe runbook](security-scanning-probe-failure.md).

---

## Recovery

1. Look at the mirror in the API server's log. A healthy run ends with `Completed mirror`:

    ```bash
    kubectl --context pvek8s -n ci logs deploy/dependency-track-api-server --since=48h \
      | grep -E 'MirrorVulnDataSourceActivity|VulnDataSource\]' | tail -30
    # → Completed mirror; processed N vulnerabilities ... [vulnDataSourceName=nvd]
    ```

2. Errors or no completion? Check the source's settings in Dependency-Track (**Administration → Vulnerability Sources**): enabled, and any token still valid.

3. Check that the cluster can reach the upstream. For NVD:

    ```bash
    kubectl --context pvek8s -n ci run feed-check --rm -it --restart=Never --image=curlimages/curl -- \
      -sI https://nvd.nist.gov/feeds/json/cve/2.0/nvdcve-2.0-modified.meta
    ```

4. If the mirror looks stuck rather than failing, restart the API server. Analysis and the CVE checker's notifications pause while it starts:

    ```bash
    kubectl --context pvek8s -n ci rollout restart deploy/dependency-track-api-server
    ```

5. If the upstream itself has stopped publishing, there is nothing to fix here. Record it, and expect the budget to recover once publishing resumes.

---

## Verification

```bash
kubectl --context pvek8s -n ci rollout status deploy/dependency-track-api-server
ssh macro 'curl -s "127.0.0.1:9472/probe?target=feed-nvd"; curl -s "127.0.0.1:9472/probe?target=feed-ghsa"'
# → probe_success 1 for both, after the next mirror run and probe cycle
```

---

## References

- Related: [Probe failure](security-scanning-probe-failure.md)

The recovery commands in this runbook that change something have not yet been exercised in a real failure.
