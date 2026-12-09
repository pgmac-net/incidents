---
tags:
  - runbook
  - security-scanning
  - sre-harness
---

# Security Scanning: Finding Issues Not Triaged

**Service:** security-scanning (SRE harness gateway on macro)
**First observed:** not yet seen as an SLO burn; written with the service
**Work:** [pgmac-net/homelabia#296](https://github.com/pgmac-net/homelabia/issues/296), [#434](https://github.com/pgmac-net/homelabia/issues/434)

If the probe journal says `input unreadable`, use the [probe runbook](security-scanning-probe-failure.md) instead.

---

## Symptom

The `security-scanning-triage` SLO burns: `probe_success{target="security-triage"}` is 0. The journal names the issues:

```bash
ssh macro 'journalctl --user -u sre-security-probe --since "-1h" --no-pager | grep triage'
# → triage failed: untriaged: <owner>/<repo>#N (...h old)
```

## Three Distinct Root Causes

Ask the gateway first. In Slack, `/sre status` has a **Security triage** section: enabled or disabled, sessions used today, what is running, and what it has given up on.

---

## Failure Mode 1 — The gateway is down or the source is disabled

### Detection

`/sre status` does not answer, shows triage disabled, or:

```bash
ssh macro 'systemctl --user is-active sre-gateway'
ssh macro 'journalctl --user -u sre-gateway --since "-24h" --no-pager | tail -40'
```

### Recovery

Fix what the journal names (an expired token, a bad site configuration, an exhausted model usage limit). A restart interrupts any incident conversation in progress, so check `/sre status` first:

```bash
ssh macro 'systemctl --user restart sre-gateway'
```

`security_triage.enabled` in the site repository switches the source on and off.

---

## Failure Mode 2 — The daily session limit is used up

### Detection

`/sre status` shows all of today's sessions used.

### Recovery

Waiting is usually right: the next day's sessions pick the backlog up. For anything urgent, triage it by hand and post the comment, or raise the limit in the site configuration with a reviewed pull request.

---

## Failure Mode 3 — Triage gave up on an issue

### Detection

`/sre status` lists it under **Given up on**: sessions ran and none posted a comment.

### Recovery

1. Find out why first (the journal around the session; the issue body itself).
2. Triage it by hand, posting as the account the harness uses. The comment's **last** line depends on the issue's own last line:
    - A package issue (`<!-- dt-pkg:<key> -->`, [homelabia#575](https://github.com/pgmac-net/homelabia/issues/575)): `<!-- sre-triage:dt-pkg:<key>:<hash> -->`. The hash is the first 12 hex characters of the SHA-1 of the issue's `dt-advisories` fingerprints, sorted and joined by single spaces: `printf '%s' "dt:p:CVE-1 dt:p:CVE-2" | sha1sum | cut -c1-12`. A new advisory changes the hash, so the issue needs triage again.
    - An older per-advisory issue (`<!-- dt:<project>:<vulnId> -->`): `<!-- sre-triage:<fingerprint> -->`.
3. To let the gateway retry instead: stop it, remove the issue's entries from `attempts` and `gave_up` in `~/.local/state/sre-harness/gateway/security.json`, and start it again. Keep a copy of the file.

An issue that has been resolved but is still open should be closed, or carry `status:in-review`; both take it out of scope.

---

## Verification

```bash
ssh macro 'curl -s "127.0.0.1:9472/probe?target=triage"'
# → probe_success 1 on the probe cycle after the comments are posted
```

---

## Quick Reference

| Signal | Mode 1 (gateway) | Mode 2 (daily limit) | Mode 3 (gave up) |
|---|---|---|---|
| `/sre status` | No answer or disabled | All sessions used | "Given up on" |
| Fix | Fix and restart | Wait, or triage by hand | Triage by hand |
| Data at risk? | No | No | No |

---

## References

- Gateway: `plugins/sre-harness/gateway/README.md` in pgmac-net/claude-plugins
- Related: [Probe failure](security-scanning-probe-failure.md), [Detection overdue](security-scanning-detection-overdue.md)

The recovery commands in this runbook that change something have not yet been exercised in a real failure.
