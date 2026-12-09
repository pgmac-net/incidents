---
tags:
  - runbook
  - security-scanning
  - n8n
  - dependency-track
---

# Security Scanning: New Finding Has No Issue

**Service:** security-scanning (Dependency-Track → n8n → GitHub)
**First observed:** not yet seen as an SLO burn; written with the service
**Work:** [pgmac-net/homelabia#296](https://github.com/pgmac-net/homelabia/issues/296), [#434](https://github.com/pgmac-net/homelabia/issues/434), [#505](https://github.com/pgmac-net/homelabia/issues/505)

If the probe journal says `input unreadable`, use the [probe runbook](security-scanning-probe-failure.md) instead.

---

## Symptom

The `security-scanning-detection` SLO burns: `probe_success{target="security-detection"}` is 0. The journal lists the findings that should have an issue:

```bash
ssh macro 'journalctl --user -u sre-security-probe --since "-1h" --no-pager | grep detection'
# → detection failed: no issue: dt:<project>:<vulnId> (...)
```

Keep that output private: do not paste it into a public issue, PIR or chat.

## Four Distinct Root Causes

An issue is filed like this: a Dependency-Track notification reaches an n8n webhook, which queues it (`dt_queue`); a scheduled drain files queued findings one at a time. Check the queue row for the finding's fingerprint first. It tells the modes apart.

In n8n, open **Data tables**: `dt_queue` (one row per fingerprint, with `status` and `last_error`), `dt_issue_state` (rate-limit pause and drain lease) and `dt_findings` (what was filed or deliberately not).

---

## Failure Mode 1 — The notification never arrived

### Detection

No `dt_queue` row and no recent execution of the **Dependency-Track to GitHub issues** workflow for that finding. Dependency-Track's log shows webhook publishing failures:

```bash
kubectl --context pvek8s -n ci logs deploy/dependency-track-api-server --since=48h \
  | grep 'publish-notification' | tail -20
```

Occasional `request timed out` retries during bursts of analysis are normal and succeed on a later attempt. A failure that reaches the final attempt loses the notification.

### Recovery

1. Check the notification rule in Dependency-Track (**Administration → Notifications**) is enabled and points at the n8n webhook.
2. Check the n8n workflow is active and its webhook credential matches the header the rule sends.
3. The missed finding is still picked up by the daily `sbom-scanner summaries` run, in the project's summary issue. To file it by hand, use the account the CVE checker files issues as (the probe ignores other authors). Individual issues are one per package version ([homelabia#575](https://github.com/pgmac-net/homelabia/issues/575)):
    - **The package version already has an issue** (an open or closed issue whose last line is `<!-- dt-pkg:<project>:<component>@<version> -->`): add the advisory's fingerprint `dt:<project>:<vulnId>` to its `<!-- dt-advisories: ... -->` line, directly above that last line, and add a row to its advisory table. Reopen it if it is closed. Then comment on it with `<!-- dt-advisory-added -->` as the comment's last line, so the triage probe gives it a fresh triage window.
    - **Otherwise**: create an issue with the `security` label whose body ends with `<!-- dt-advisories: dt:<project>:<vulnId> -->` and then `<!-- dt-pkg:<project>:<component>@<version> -->` as the **last** line. Use the parts from the finding's `dt_queue` payload (`packageKey`, `fingerprint`); its `body` is the rendered issue.

---

## Failure Mode 2 — The queue is not draining

### Detection

`dt_queue` has rows with `status=queued` that are not moving. `dt_issue_state.resume_after` is in the future (GitHub rate limit), or the workflow's scheduled executions are failing.

### Recovery

A rate-limit pause clears by itself; wait for `resume_after`. Otherwise open the failed execution in n8n and fix the node it names (usually a credential). A `lease_until` left behind by a crashed run expires on its own after a few minutes.

---

## Failure Mode 3 — The finding was refused

### Detection

The `dt_queue` row has `status=refused` and a reason in `last_error`; the same reason was posted to Slack. Common causes: an invalid or doubled `repo:` tag on the Dependency-Track project, or a failed GitHub lookup.

### Recovery

Fix the cause (usually the project's `repo:` tag), then set that row's `status` back to `queued`. The next drain retries it.

---

## Failure Mode 4 — Deliberately not filed

### Detection

`dt_findings` has a row for the fingerprint with `kind` set to `dependabot` (a Dependabot issue already covers it), or to the legacy `summary-overflow` (see below). `individual` rows have an issue number.

### Recovery

For `dependabot`, nothing: the Dependabot issue covers the finding. If the probe still fails, its marker does not match; file the issue by hand (as in Mode 1, step 3).

`summary-overflow` rows come from the old daily cap of 20 high issues, removed in [n8n-workflows#20](https://github.com/pgmac-net/n8n-workflows/pull/20) ([homelabia#505](https://github.com/pgmac-net/homelabia/issues/505)). A row of any kind makes the workflow treat the finding as known, and the scanner files only urgent findings, so such a finding never gets an issue. If one turns up:

1. Copy the finding's row from `dt_queue` (its `payload` is the rendered issue).
2. Delete the `summary-overflow` row from `dt_findings` (REST `DELETE /api/v1/data-tables/<id>/rows/delete`, `dryRun=true` first: the filter must match only the rows you mean).
3. Insert a fresh `dt_queue` row with that `payload`, `status=queued`, `attempts=0`. The next drain (2 min) files it.

After that change no new `summary-overflow` rows appear. If one does, the workflow was rolled back to an older version.

---

## Verification

```bash
ssh macro 'curl -s "127.0.0.1:9472/probe?target=detection"'
# → probe_success 1 on the probe cycle after the issue exists
```

---

## Quick Reference

| Signal | Mode 1 (no notification) | Mode 2 (not draining) | Mode 3 (refused) | Mode 4 (not filed) |
|---|---|---|---|---|
| `dt_queue` row | none | `queued` | `refused` | `done` |
| Look at | DT log, rule | `dt_issue_state`, executions | `last_error` | `dt_findings.kind` |
| Fix | Rule or webhook | Wait or fix node | Fix tag, requeue | Requeue (legacy overflow) |
| Data at risk? | No | No | No | No |

---

## References

- Related: [Probe failure](security-scanning-probe-failure.md), [Triage overdue](security-scanning-triage-overdue.md)

The recovery commands in this runbook that change something have not yet been exercised in a real failure.
