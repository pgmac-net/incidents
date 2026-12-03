---
tags:
  - runbook
  - security-scanning
  - monitoring
---

# Security Scanning Probe Failure

**Service:** security-scanning (`sre-security-probe` on macro)
**First observed:** not yet seen in production; written with the service
**Work:** [pgmac-net/homelabia#296](https://github.com/pgmac-net/homelabia/issues/296), [#434](https://github.com/pgmac-net/homelabia/issues/434)

Start here if **several** security-scanning SLOs burn at once, or if the probe journal says `input unreadable`.

---

## Symptom

One or more `probe_success{job="sre-probe",target=~"security-.+"}` series read 0 or are missing. Every target fails closed: a result that is stale, or an input that cannot be read, counts as a failure.

## Four Distinct Root Causes

Check the journal first. It names the reason.

```bash
ssh macro 'systemctl --user is-active sre-security-probe sre-probes'
ssh macro 'journalctl --user -u sre-security-probe --since "-1h" --no-pager | tail -30'
ssh macro 'curl -s "127.0.0.1:9472/probe?target=detection"'   # coverage, feed-nvd, feed-ghsa, detection, triage
```

A healthy target returns `probe_success 1`. HTTP 503 means the first cycle after a start has not finished (about a minute).

---

## Failure Mode 1 — The service is down or wedged

### Detection

The unit is not `active`, or `curl` cannot connect, or every target reads 0 with no new journal lines for longer than a few refresh cycles.

### Recovery

```bash
ssh macro 'systemctl --user restart sre-security-probe'
```

If the unit is missing or the script is stale, redeploy from the ansible repo:

```bash
ansible-playbook -i inventory/hosts.ini sre-probes.yml --limit macro.int.pgmac.net
```

### Verification

All five targets answer with `probe_success 1` (or name a real failure in the journal) within two minutes.

---

## Failure Mode 2 — Series missing in Grafana but the probe answers locally

### Detection

`curl` on macro is fine, but the series are absent in Grafana Cloud. Alloy (`sre-probes`) scrapes the probe and ships it.

### Recovery

```bash
ssh macro 'journalctl --user -u sre-probes --since "-30min" --no-pager | tail -30'
ssh macro 'systemctl --user restart sre-probes'
```

A restart interrupts **every** synthetic probe on macro for a short time, not only this one.

### Verification

`probe_success{job="sre-probe",target=~"security-.+"}` returns data in Grafana Explore.

---

## Failure Mode 3 — A credential is rejected

### Detection

```text
<target> failed: input unreadable: ...: HTTP 401
<target> failed: input unreadable: cannot read credential file ...
<target> failed: input unreadable: cannot sign the GitHub App JWT ...
```

Dependency-Track errors affect `coverage`, both feeds and `detection`. GitHub errors affect `detection` and `triage`.

### Recovery

1. Create a new key. Dependency-Track: **Administration → Access Management → Teams**, the read-only harness team, add an API key. GitHub: the read-only harness reader App, **Private keys → Generate**.
2. Put it in macro's vault. `secrets.yaml` is a whole-file vault, so edit it, never append plaintext:

    ```bash
    ansible-vault edit inventory/host_vars/macro.int.pgmac.net/secrets.yaml
    ```

    Variables: `security_probe_dt_key`, `security_probe_app_key`.

3. Deploy with the command in Failure Mode 1.
4. Delete the old key.

If the playbook reports that the probe was left out, a vault value is missing or malformed.

### Verification

The journal stops logging `input unreadable` after the next refresh cycle.

---

## Failure Mode 4 — Dependency-Track or GitHub is unavailable

### Detection

`input unreadable` with a timeout, connection error, 5xx, or a GitHub rate limit. One unreadable project is enough to fail the `detection` target, and the journal names it.

### Recovery

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://dtrack.int.pgmac.net/api/version   # → 200
kubectl --context pvek8s -n ci get deploy dependency-track-api-server
kubectl --context pvek8s -n ci logs deploy/dependency-track-api-server --since=30m | tail -50
```

Fix the dependency. The probe retries on its next cycle; no restart is needed. Dependency-Track is slow while it analyses newly uploaded BOMs, so a single failed cycle straight after the nightly uploads usually clears by itself.

### Verification

The next cycle logs no failure.

---

## Re-seeding the detection state

The probe remembers which serious findings it has already seen, in `~/.local/state/sre-probes/security-seen.json` on macro. If that file is lost or corrupt (`detection` logs `cannot read ...security-seen.json`):

```bash
ssh macro 'mv ~/.local/state/sre-probes/security-seen.json ~/.local/state/sre-probes/security-seen.json.bad; systemctl --user restart sre-security-probe'
```

The next cycle records everything present as already known. **Anything that was overdue at that moment is no longer flagged**, so before re-seeding, read the journal and deal with the listed items first.

---

## Quick Reference

| Signal | Mode 1 (down) | Mode 2 (not shipped) | Mode 3 (credential) | Mode 4 (dependency) |
|---|---|---|---|---|
| Unit active | No / wedged | Yes | Yes | Yes |
| Local `curl` | Fails or all 0 | `1` | `0` | `0` |
| Journal | Silent or crash | Fine | `HTTP 401`, credential file, JWT | timeout, 5xx, rate limit |
| Fix | Restart / redeploy | Restart `sre-probes` | New key in vault | Fix dependency |
| Data at risk? | No | No | No | No |

---

## References

- Probe design: `docs/sre-probes-security-296.md` in pgmac-net/ansible
- Related: [Feeds stale](security-scanning-feeds-stale.md), [Coverage stale](security-scanning-coverage-stale.md), [Detection overdue](security-scanning-detection-overdue.md), [Triage overdue](security-scanning-triage-overdue.md)

The recovery commands in this runbook that change something have not yet been exercised in a real failure.
