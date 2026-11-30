---
title: 2026-11-19 macro CPU overheating
date: 2026-11-19
severity: P3
services: [monitoring]
resolution: Resolved
duration: ~5d 11h (first CRITICAL 2026-11-19 02:51 to last non-OK 2026-11-24 14:13 AEST); closed 2026-11-30 20:31
impact: >-
  macro, the host that runs Nagios, reached 90-92C on six consecutive nights and once by day, two
  to three hours a night, with CRITICAL notifications suppressed for part of every night.
  Some checks run from macro blipped. No service outage and no data loss; a thermal shutdown would
  have taken Nagios, the registry and Plex with it.
tags:
  - macro
  - nagios
  - monitoring
  - temperature
  - thermal
  - plex
  - cpu
  - disk
  - flapping
  - sre-harness
---

# Post Incident Review: macro CPU Overheating — Plex Overnight Analysis, Thin Cooling Headroom and Suppressed Alerts

## Executive Summary

From 02:51 AEST on 2026-11-19, the CPU package temperature on macro (the physical host that runs Nagios) reached CRITICAL (90C or more, peak 92C) every night for six nights, between about 02:45 and 05:30, and once in daytime on 24 November. macro also hosts the container registry, Plex, PostgreSQL for n8n and the Samba DNS container. Nothing went down, but a thermal shutdown would have removed the site's only monitoring. Unattended triage opened a record on the fourth night (22 November 03:41) and a responder promoted it on 24 November.

The heat came from Plex Media Server's overnight maintenance (window 02:00-05:00). Plex's CPU-heavy analysis had warmed the host overnight for months: Nagios logged WARNING or CRITICAL on many nights from late September. After the Plex upgrade to 1.43.6.11100 at 19:35 on 18 November, peak CPU use overnight rose from about 20% to 37-51% busy, and the temperature crossed CRITICAL the next night. The upgrade is the only change found that lines up with that step. The mechanism inside Plex is not proven.

Two other chains made it worse. macro has little cooling margin: at 37-51% busy it reached 90-92C, and it has hit CRITICAL on 26 days since July, with no cooling inspection on record. And the alerting did not escalate: Nagios flap detection suppressed CRITICAL notifications on all six nights, the first three nights' alerts did not become an incident, and no per-process history existed to say what was running.

The responder turned off four Plex analysis settings (deep media analysis, upgrade media analysis, loudness analysis, sonic analysis) and installed Plex 1.43.6.11212, all between 18:39 and 18:48 on 24 November. The next six nights (25-30 November) had no temperature alert, and overnight CPU fell to 2% user. 'Upgrade media analysis' was turned back on from 25 November and is ruled out as the sole cause. Because the settings and the new build changed together, the remaining three settings and the build cannot be separated. This is follow-up work, as are the cooling, the disk and the alerting.

---

## Timeline (AEST — UTC+10)

Times from the incident timeline, the Nagios log, SAR and the Plex server log. Where the timeline and those logs disagree, the logs are used and the difference is listed under [Corrections](#corrections-to-the-live-timeline).

| Time | Event |
| ---- | ----- |
| **Jul – 18 Nov** | Nagios logs macro temperature CRITICAL on 20 days between 21 July and 20 October and WARNING or worse on many nights from late September. HARD states notify Slack; no incident record is found |
| **18 Nov 02:40–05:30** | Last night before the upgrade: user CPU ~16% (peak 17.5%), temperature up to ~78C (WARNING) |
| **18 Nov 19:35** | plexmediaserver upgraded 1.43.5.11079 → 1.43.6.11100 (dpkg.log) |
| **19 Nov 02:49 / 02:51** | Temperature WARNING 86C, then **first CRITICAL 90C**; HARD CRITICAL 91C at 02:53, notified. Flapping from 03:42 |
| **20 Nov 02:45–04:07** | Second night: CRITICAL 91-92C. Triage session catalog-55 (a dqlite record) sees it, calls it a separate macro thermal problem and raises it in the channel. It is dismissed at 11:19 with the heat as a follow-up outside the record |
| **21 Nov 04:00, 04:35** | Third night: HARD CRITICAL 91C, flapping. homelabia#286 is filed the same afternoon (14:11) |
| **21 Nov 14:03–14:30** | Separate daytime iowait episode (catalog-72); dismissed as a Claude Code session on macro |
| **22 Nov 03:41** | **Detected:** unattended triage opens catalog-86 for WARNING 78C. No runbook matches |
| **22 Nov 04:03** | Nagios flags the check as flapping. CRITICAL 92C at 04:12 sends no notification; the next message is OK at 06:30 |
| **22 Nov 04:15** | Triage raises severity P4 → P3. Cause guessed: a nightly backup |
| **22 Nov 07:08** | Responder joins; believes a Minecraft backup is responsible |
| **23 Nov 03:03** | HARD CRITICAL 90C (notified). Flapping from 03:23, when CRITICAL 91C is suppressed; 87-92C until ~04:43 |
| **24 Nov 03:20–04:39** | CRITICAL 90-92C again, flapping from 03:45. Heaviest load of any night: user 34%, system 10%, iowait 39% (04:09) |
| **24 Nov 14:04–14:13** | Daytime spike: WARNING 87C, **CRITICAL 92C at 14:06** (SOFT), WARNING 80C notified at 14:08, OK at 14:13. Four Plex "credits" scanner logs end 14:07-14:08 |
| **24 Nov 18:17** | Responder suggests the Sunday media backup; agent shows its `0 1 * * 0` schedule cannot explain five consecutive nights |
| **24 Nov 18:30** | SAR and Grafana show the nightly window, the step change on 19 Nov and the Plex upgrade; Plex's Butler runs music analysis nightly from ~02:24 |
| **24 Nov 18:33** | Promoted to incidents-110 |
| **24 Nov 18:39–18:45** | Responder turns off deep media analysis (18:39) and upgrade media analysis (~18:45) in Plex, and sets loudness and sonic analysis to Never (~18:43) |
| **24 Nov 18:46–18:48** | Responder installs plexmediaserver 1.43.6.11212; settings confirmed off afterwards |
| **25 Nov 02:00–07:00** | First night with the fix: no temperature alert |
| **25 Nov 19:20** | 'Upgrade media analysis' turned back on as a one-setting-per-night test |
| **26–30 Nov** | Five more nights with no temperature alert |
| **27 Nov 10:20–16:30** | Daytime disk-bound episode on sda (90-97% busy); no heat; writer not identified. Requests to run `iotop` and `lsblk` expire |
| **30 Nov 20:31** | Responder closes the incident; severity P3 final |

---

## Root Causes

### The Infinite How's Chain

> _"The infinite how's" methodology: at each causal step, ask "how?" rather than accepting
> the surface answer. Keep drilling until reaching an actionable, preventable cause._

---

#### Chain 1: macro reached 92C overnight — Plex analysis work with no limit on a shared host

##### How did the CPU package reach 90-92C on six nights?

It ran at 37-51% busy for two to three hours in the 02:45-05:30 window, every night from 19 to 24 November. SAR gives the averages for 02:40-05:30: user CPU 16.0% on the night of 18 November, then 23.1%, 24.4%, 23.3%, 15.0%, 24.9% and 20.5% on the nights of 19-24 November, with system time rising from 2.6% to 5-9%. Temperature follows it exactly.

![macro CPU by mode, 15-30 Nov: overnight user CPU peaks at 16-18% until 18 Nov, 27-34% on 19-24 Nov, and below 10% from 25 Nov after the Plex settings and build changed on 24 Nov](img/2026-11-19-macro-cpu-overheat-plex-analysis/macro-cpu-onset-recovery.svg)

*macro CPU by mode, 15-30 November (sysstat). The nightly `%usr` block doubles from 19 November, the night after the Plex upgrade, and disappears from 25 November. Note `%nice` on 24 November at about 14:05 and the separate `%iowait` block on 27 November, which are the daytime spike and the disk episode.*

![macro Check system temperature, 17-26 Nov: 78C on the night of 18 Nov, about 88C on the nights of 19-21 and 23-24 Nov, 78C on 22 Nov, and no peak from 25 Nov](img/2026-11-19-macro-cpu-overheat-plex-analysis/macro-temperature-nagios.png)

*Nagios `Check system temperature` on macro (x86_pkg_temp; warning 75C, critical 90C), 17-26 November. The graph is an averaged view, so its peaks are below the 92C readings in the log: ~78C on the night of 18 November (before the upgrade), then ~88C on five of the next six nights, then nothing from 25 November.*

##### How did the load get that high?

Plex Media Server's scheduled maintenance ran CPU-heavy analysis. Its window is 02:00-05:00, and the CPU-heavy phase sits inside it and runs over by up to 40 minutes while a task finishes. The Plex server log records the Butler's MusicAnalysis task between 02:00 and 04:59 on every night that reached CRITICAL, and nothing after the settings changed on 24 November. On 24 November deep and loudness analysis scanners also ran at 02:40-02:44.

##### How did it jump on 19 November?

plexmediaserver went from 1.43.5.11079 to 1.43.6.11100 at 19:35 on 18 November. Idle user CPU also changed that evening (about 3.4% to 1.8%), so the new build changed Plex's behaviour at the same time. No other change on macro lines up. This is correlation, not a proven mechanism: 'Upgrade media analysis' is ruled out as the sole cause by the tests of 26-30 November, and three settings (deep media, loudness, sonic) and the second build (1.43.6.11212, 24 November) were not tested separately. MusicAnalysis logged the same three decode errors nightly since at least 9 November, so those errors did not start with the upgrade.

##### How could Plex use that much of a shared host?

plexmediaserver.service has no CPU limit: `CPUQuotaPerSecUSec=infinity`, `CPUWeight` unset, `Nice=0`. Plex shares macro with Nagios and the registry, and its maintenance runs unattended while nobody watches. Nice or ionice would not have helped: a niced job on an idle host still takes the whole CPU and runs just as hot, and the sda scheduler is mq-deadline, which ignores `ionice -c3`. The 24 November 14:06 CRITICAL shows this: four Plex credits scanner logs end at 14:07-14:08 and `%nice` was 17.6% of CPU in that sample, so the scanners are the likely niced load, and the package still hit 92C.

##### How was an unbounded workload on the monitoring host not prevented?

→ ACTIONABLE ROOT CAUSE: Plex is not managed as a service with limits or an owner. It is absent from the catalog, its unit carries no resource control, and upgrades are installed by hand with no check of resource use afterwards. Actions: cap Plex CPU and find the task ([homelabia#400](https://github.com/pgmac-net/homelabia/issues/400)); catalogue macro's shared role ([sre-catalog#124](https://github.com/pgmac-net/sre-catalog/issues/124)).

---

#### Chain 2: A modest load reached CRITICAL — macro has thin cooling headroom

##### How did the host reach 90-92C when it was only half busy?

Package temperature rose to 92C at 37-51% average busy, and in the 24 November daytime spike at about 27% busy averaged over ten minutes. The critical trip is 98C (`high` 80C), so it ran within 6C of the trip point.

![macro CPU, 24 Nov 12:30-16:00: %nice rises to 17.6% at 14:00-14:10 while %usr stays under 5%](img/2026-11-19-macro-cpu-overheat-plex-analysis/macro-cpu-24nov-daytime-spike.svg)

*24 November, 12:30-16:00 AEST. The spike is in `%nice` (17.6%), not `%usr` (4.8%): a query on user time alone made this look like a light burst. 14:10 is the end of the ten-minute sample containing the 14:06 CRITICAL.*

##### How is the cooling unable to hold that load?

The host is an i7-2600 (3.4 GHz, 2011 generation) in a Dell chassis. Idle package temperature is 52C, so there are about 40C between idle and CRITICAL. No record of fan speed, paste or heatsink condition exists, so whether the cooling is degraded is unproven. `sensors` exposes coretemp only, with no fan reading.

##### How has it run hot for months without action?

Nagios logged temperature CRITICAL on 26 days between 21 July and 24 November 2026. Those include 17 alerts on 21 July, 32 on 16-20 October, and 26 on 19-24 November. They cleared by themselves by morning; no incident record or issue for them was found before November.

##### How was the trend not recognised?

Nothing counts repeat CRITICALs on one check over weeks, and the WARNING threshold (75C) was crossed on many nights from late September, so the alert carried little information. Grafana holds no temperature metric for macro.

##### How was the cooling not inspected?

→ ACTIONABLE ROOT CAUSE: no baseline of temperature against load, and no maintenance task, exists for the host that runs Nagios. Actions: clean, inspect and baseline the cooling ([homelabia#399](https://github.com/pgmac-net/homelabia/issues/399)); export temperature to Grafana and keep per-process history ([ansible#419](https://github.com/pgmac-net/ansible/issues/419)).

---

#### Chain 3: Six nights of CRITICAL before a fix — alerts suppressed, misfiled and undiagnosable

##### How did CRITICAL alerts run from 19 November with no incident until 22 November?

Nagios notified Slack of HARD CRITICAL on 19 November (02:53), 20 November (02:50) and 23 and 24 November, and of WARNING and OK on 21 and 22 November. No record of anyone acting on them exists, and the runner, enabled on 17 November at 23:42 AEST, opened a temperature record only on 22 November at 03:41.

##### How did the runner not open a record earlier?

On 20 November the alert arrived while a triage session was open for another incident (catalog-55); that session judged it separate, raised it in the channel and left it there. catalog-55 was dismissed at 11:19 with the heat as a follow-up, and the issue for it ([homelabia#286](https://github.com/pgmac-net/homelabia/issues/286)) was filed on 21 November with no urgency. On 21 November catalog-70 was open when it fired. `max_auto_sessions` is 1. The 19 November case is unexplained.

##### How did CRITICAL go unnotified on every night?

The check uses `generic-service` with flap detection on. The temperature swings across the 90C threshold, which is the normal shape of this fault, so Nagios flags it as flapping (19 November 03:42, 20 November 03:15, 21 November 04:00, 22 November 04:03, 23 November 03:23, 24 November 03:45) and suppresses notifications until it settles. Every CRITICAL after that point sent nothing, and on 21 and 22 November no CRITICAL was notified at all, though the check reached 91C and 92C. The next message was recovery, between 06:20 and 06:46.

##### How did diagnosis take until 24 November?

The triage was refused SSH, the first Grafana query came late (the MCP server failed at first), and Grafana has no process view. Two wrong causes (Minecraft backups, then the Sunday media backup) were considered before the Plex window was found. SAR data was on the host the whole time but was not read until the responder pointed at `sargraph`. A Grafana query that looked at user CPU only missed the niced load on 24 November.

##### How was the responsible process not identified sooner?

→ ACTIONABLE ROOT CAUSE: no per-process history or thermal metric on macro, and no escalation path for a flapping CRITICAL on the monitoring host. Actions: alert on CRITICAL while flapping ([nagios-config#75](https://github.com/pgmac-net/nagios-config/issues/75)); per-process history and thermal metric ([ansible#419](https://github.com/pgmac-net/ansible/issues/419)); find the runner gap ([sre-catalog#123](https://github.com/pgmac-net/sre-catalog/issues/123)).

---

### CAST Analysis

> CAST asks, for each controller, why its action made sense to it at the time. It sits beside the chains above and does not replace them. The process-model entries are the reviewer's inference from the timeline, logs and code unless a source is given.

**Proximate events:** Plex's analysis held macro at 37-51% busy for two to three hours a night, and its cooling let the package reach 90-92C, within 6C of the 98C critical trip. **Hazard reached:** the host that runs the site's only monitoring operated near thermal shutdown while its own escalation was suppressed. The loss (monitoring down) did not occur.

`monitoring` has no STPA analysis, so there are no ids to reuse and nothing is proposed back. A design review of `monitoring` would cover this control structure; this review does not start one.

#### Plex Butler (automated, scheduled)

- **Responsibilities:** Finish media maintenance inside 02:00-05:00 without harming other work on the host.
- **Unsafe control actions:** *Provided in an unsafe context:* started CPU-heavy analysis every night with no regard for temperature. *Applied too long:* ran past 05:00 by up to 40 minutes, finishing the task in hand.
- **Process model flaws:** It treats the night window as spare capacity. On a dedicated media server that is reasonable; on a shared host it is not, and nothing tells it which it is on.
- **Feedback:** None on temperature or CPU budget. The only limit it has is the clock.
- **Context:** No CPU quota on its unit. Its credits scanner also runs on new media at any hour.

#### Nagios flap detection (automated)

- **Responsibilities:** Keep notification noise down while still telling people what matters.
- **Unsafe control actions:** *Not provided:* no notification for CRITICALs after flapping started, on all six nights, and none at all on 21 and 22 November.
- **Process model flaws:** It models a frequently changing state as noise. Here the state changed because a real reading of 87-92C straddled a 90C line.
- **Feedback:** It has the value (92C) but uses only the pattern of state changes. It does not weigh severity or which host it is.
- **Context:** The check inherits flap detection from `generic-service`, a default and not a choice made for temperature.

#### Unattended triage runner and session (automated)

- **Responsibilities:** Open a record for a new unhandled HARD problem on a Tier 1 host, triage it, and wait for a person.
- **Unsafe control actions:** *Not provided:* no temperature record on 19, 20 or 21 November. *Provided late:* the first record was 22 November 03:41, the fourth night.
- **Process model flaws:** On 20 November the session open for a dqlite problem correctly judged the heat separate, and did what its instructions say: mention it in the channel for a person to decide. The assumption was that a person was reading at 02:51. Later it guessed a nightly backup; the guess was reasonable on iowait evidence alone.
- **Feedback:** The runner polls check state, so flap suppression did not hide CRITICALs from it: on 22-24 November it relayed ones Nagios did not notify. It had no temperature metric in Grafana, no process list, and no SSH. Its `iotop` and `lsblk` requests expired unanswered (approvals last five minutes).
- **Context:** One automatic session at a time. The 19 November miss is unexplained and may not fit this account.

#### Responder (human)

- **Responsibilities:** Decide whether alerts are incidents, approve actions, change Plex and macro.
- **Unsafe control actions:** *Provided in an unsafe context:* a Plex upgrade on 18 November with no check of the following night. *Provided late:* the settings change came on 24 November, after six nights. Neither was visible as unsafe from what the responder could see.
- **Process model flaws:** That macro's heat was a backup's side effect. Two backups do run on macro, and the heat cleared each morning, so the belief fitted what was visible.
- **Feedback:** Months of alerts that cleared themselves, no repeat count, and, on 21 and 22 November, recovery messages with no CRITICAL before them. The figures that settled it (SAR, `dpkg.log`, Plex's log) were on the host but nothing surfaced them. Once shown them on 24 November at 18:30, the responder acted within ten minutes.
- **Context:** Every event but the one at 14:06 on 24 November was between 02:45 and 05:30.

#### Coordination

- **Two notifiers, opposite views.** Nagios suppressed the CRITICALs that the runner was relaying. Each was working as configured; neither is documented as the escalation path for this case.
- **Triage and responder each expected the other to act.** Triage raised the heat in the channel and stopped; the dismissal on 20 November carried it as a follow-up; the issue followed the next day with no urgency. No controller owned it in between.
- **Plex and macro's other work share one CPU, disk and heatsink with no arbiter.** The disk has the same gap: `ionice` is ignored by its scheduler.
- **Nagios monitors its own host.** The controller that should report the hazard is inside it.

#### What the control structure needs

| Need | Where |
| ---- | ----- |
| A limit on Plex that does not depend on Plex, and feedback after an upgrade | [homelabia#400](https://github.com/pgmac-net/homelabia/issues/400) |
| CRITICAL temperature notified whatever the flap state | [nagios-config#75](https://github.com/pgmac-net/nagios-config/issues/75) |
| A separate alert gets an owner and a record | [sre-catalog#123](https://github.com/pgmac-net/sre-catalog/issues/123) |
| Process and temperature feedback | [ansible#419](https://github.com/pgmac-net/ansible/issues/419) |
| Read-only diagnostics that do not wait on an approval at night | [sre-catalog#124](https://github.com/pgmac-net/sre-catalog/issues/124) |
| Repeat CRITICALs counted and shown to a person | [sre-catalog#131](https://github.com/pgmac-net/sre-catalog/issues/131) |

---

## Impact

### Services Affected

| Service | Impact | Duration |
| ------- | ------ | -------- |
| monitoring (Nagios on macro) | Risk of thermal shutdown; some checks run from macro blipped: `Check all pods` CRITICAL at ~03:58 and WARNING at ~04:13, ingress SLO check CRITICAL at ~04:04 (22 November) | Two to three hours a night, 19-24 November |
| Plex | Overnight analysis heavier; loudness and sonic analysis and deep analysis now off | From 24 November (deliberate) |
| Registry, PostgreSQL (n8n), Samba DNS on macro | Same thermal exposure; no failure seen | As above |

The blips are unproven as an effect of the heat: macro being slow is the likely reason.

### Duration

- **Total incident window:** ~5d 11h, from first CRITICAL 19 November 02:51 to last non-OK 24 November 14:13 AEST. Detected (catalog-86) 22 November 03:41
- **Fix:** 24 November 18:39-18:48 AEST
- **Confirmed and closed:** 30 November 20:31, after six nights without an alert
- **Expected recovery time (with documented procedure):** ~10 min to apply, then one night to confirm

### Scope

- Host: macro only
- Data loss: none
- User-visible impact: none confirmed
- Not affected: the pvek8s cluster. A separate cluster DNS and cloudflare-tunnel problem was noted on 27 November during the disk episode. A causal link with macro is unconfirmed and it is not part of this review.

---

## Resolution Steps Taken

### Phase 1: Diagnosis

1. Nagios showed `Check system temperature`, `CPU Stats` and `Load Average` alerting together and only overnight.
2. Grafana and SAR showed the nightly pattern (start about 02:00, CPU-heavy from about 02:40 to 05:30).
3. `dpkg.log` showed the Plex upgrade at 19:35 on 18 November, the only change that lines up with the step on 19 November.
4. Plex's server log showed the Butler's MusicAnalysis running nightly.
5. Ruled out: the Sunday media backup (`0 1 * * 0`, one night of five, and no 01:00 activity in the 22 November SAR data), the Minecraft backups (every eight hours, but the heat is nightly) and `postgresql-backup.timer`, which makes the 02:00-02:40 disk burst but no heat.

### Phase 2: Fix (by the responder, in the Plex UI)

1. Settings → Scheduled Tasks: **Perform extensive media analysis during maintenance** off (18:39).
2. Settings → Library: **Analyze audio tracks for loudness** and **... for sonic features** set to Never (~18:43).
3. Settings → Scheduled Tasks: **Upgrade media analysis during maintenance** off (~18:45).
4. plexmediaserver upgraded to 1.43.6.11212 (18:46-18:48). Settings confirmed still off.
5. 25 November 19:20: upgrade media analysis turned back on as a test. No heat on 26-30 November.

Also done, with no effect on this fault: the Sunday media backup cron line was given `nice -n 19 ionice -c3`.

### Phase 3: Confirmation

Nagios `Check system temperature` had no WARNING or CRITICAL after 24 November 14:13. SAR user CPU in 02:40-05:30 was 2.0-2.2% on every night from 25 to 30 November (peak 2.9-5.1%).

---

## Verification

```bash
# On macro. Overnight CPU, all modes; expect user+nice+system under ~7% at any sample
LC_ALL=C sar -u -f /var/log/sysstat/sa30 -s 02:40:00 -e 05:30:00
# → user ~2%, nice ~0%, system ~1%, no block from 02:40 to 05:30

# Temperature history from Nagios' log: expect no WARNING/CRITICAL lines after 24 Nov 14:13
docker exec nagios4 sh -c 'cd /opt/nagios/var; grep -hE "SERVICE ALERT: macro;Check system temperature;(WARNING|CRITICAL)" nagios.log archives/nagios-11-2[6-9]-2026-00.log archives/nagios-11-30-2026-00.log'
# → (empty)

# Current package temperature
sensors | grep "Package id 0"
# → +50C to +55C when idle (high 80C, crit 98C)
```

---

## Preventive Measures

### Immediate Actions Required

1. **Page on temperature CRITICAL even while the check is flapping** (High)
    - Chain 3: suppression hid 91-92C on the host that runs Nagios.
    - Issue: [pgmac-net/nagios-config#75](https://github.com/pgmac-net/nagios-config/issues/75)
2. **Find which Plex task overheats macro, and cap Plex CPU** (Medium)
    - Chain 1: settings and build changed together; nothing limits the next task. Credits detection is still on.
    - Issue: [pgmac-net/homelabia#400](https://github.com/pgmac-net/homelabia/issues/400)

### Longer-Term Improvements

3. **Replace macro's system disk with an SSD** (High)
    - Disk finding below. Planned now, before it is forced.
    - Issue: [pgmac-net/homelabia#398](https://github.com/pgmac-net/homelabia/issues/398)
4. **Identify the daytime small-write load on sda** (Medium)
    - Open observation from this incident; extends the existing issue.
    - Issue: [pgmac-net/homelabia#286](https://github.com/pgmac-net/homelabia/issues/286)
5. **Clean and inspect macro's cooling, record a baseline** (Medium)
    - Chain 2.
    - Issue: [pgmac-net/homelabia#399](https://github.com/pgmac-net/homelabia/issues/399)
6. **Per-process CPU/disk history and CPU temperature on macro** (Medium)
    - Chains 2 and 3.
    - Issue: [pgmac-net/ansible#419](https://github.com/pgmac-net/ansible/issues/419)
7. **Find why triage did not open a record on 19-21 November** (Medium)
    - Chain 3.
    - Issue: [pgmac-net/sre-catalog#123](https://github.com/pgmac-net/sre-catalog/issues/123)
8. **Catalogue macro's shared role; give the agent a local read path** (Low)
    - Chains 1 and 3; catalog findings below.
    - Issue: [pgmac-net/sre-catalog#124](https://github.com/pgmac-net/sre-catalog/issues/124)
9. **audit.py commit: handle a promoted incident whose triage state was cleared** (High)
    - Incident process: the audit log of this incident could not be committed (see Audit Log).
    - Issue: [pgmac-net/claude-plugins#75](https://github.com/pgmac-net/claude-plugins/issues/75)
10. **Report checks that repeatedly go CRITICAL and self-clear** (Medium)
    - CAST (responder feedback); chains 2 and 3.
    - Issue: [pgmac-net/sre-catalog#131](https://github.com/pgmac-net/sre-catalog/issues/131)

---

## Lessons Learned

### What Went Well

- Triage typed every alert into one record, so three nights' alerts became one picture, and it predicted the next night correctly.
- The schedule check corrected a wrong hypothesis before it was relied on: the Sunday-only media backup could explain only one night of five.
- One-setting-per-night testing ruled out 'Upgrade media analysis'.
- SAR (kept on the host) outlived the question and settled it.

### What Didn't Go Well

- Nagios and Slack had shown this fault for months. Repeated CRITICALs were never turned into work.
- CRITICALs on 19-21 November did not open a record of their own.
- Two wrong causes were pursued before the host's own data was read.
- `iotop`, `lsblk` and `nagios-graph.sh` were all unavailable when needed (expired approvals, no SSH to itself), so the 27 November writer is still unknown.
- Four settings and a new build changed together, so the cause inside Plex is not isolated.
- Claims made during the incident were not checked against SAR, and some were wrong (below).

### Surprise Findings

- A niced job runs just as hot as any other on an idle host.
- Idle user CPU on macro fell from 3.4% to 1.8% on the evening of the upgrade.
- Plex's credits scanner probably makes macro CRITICAL in daytime, outside the maintenance window.
- The host that hosts Nagios has been crossing CRITICAL on a monthly cadence since July.

### Corrections to the live timeline

The incident timeline was written as it happened. Checked against logs at review:

- **First CRITICAL was 19 November 02:51**, not 21 November 04:40.
- **24 November 14:08 was not a light burst.** Nagios has CRITICAL 92C at 14:06 (SOFT) and WARNING 80C at 14:08; CPU was ~27% busy including 17.6% niced, which the Grafana user-CPU query did not include. Plex credits detection is the likely cause.
- **The 27 November disk episode lasted about 6h10m (10:20-16:30)**, not 14 hours; the 23:44 alert was a separate short burst at 23:41-23:50.
- The closing summary says the overnight heat ran "from at least 22 November": it ran from 19 November, and overnight WARNINGs from months before.

---

## Action Items

| #   | Action | Priority | GitHub |
| --- | ------ | -------- | ------ |
| 1   | Page on temperature CRITICAL while flapping | High | [pgmac-net/nagios-config#75](https://github.com/pgmac-net/nagios-config/issues/75) |
| 2   | Find the Plex task responsible; cap Plex CPU | Medium | [pgmac-net/homelabia#400](https://github.com/pgmac-net/homelabia/issues/400) |
| 3   | Replace macro's system disk with an SSD | High | [pgmac-net/homelabia#398](https://github.com/pgmac-net/homelabia/issues/398) |
| 4   | Identify the daytime small-write load on sda | Medium | [pgmac-net/homelabia#286](https://github.com/pgmac-net/homelabia/issues/286) |
| 5   | Clean and inspect macro cooling; record baseline | Medium | [pgmac-net/homelabia#399](https://github.com/pgmac-net/homelabia/issues/399) |
| 6   | Per-process history and CPU temperature on macro | Medium | [pgmac-net/ansible#419](https://github.com/pgmac-net/ansible/issues/419) |
| 7   | Find why triage opened no record on 19-21 November | Medium | [pgmac-net/sre-catalog#123](https://github.com/pgmac-net/sre-catalog/issues/123) |
| 8   | Catalogue macro's shared role; agent read path | Low | [pgmac-net/sre-catalog#124](https://github.com/pgmac-net/sre-catalog/issues/124) |
| 9   | audit.py commit: handle a promoted incident whose triage state was cleared | High | [pgmac-net/claude-plugins#75](https://github.com/pgmac-net/claude-plugins/issues/75) |
| 10  | Report checks that repeatedly go CRITICAL and self-clear | Medium | [pgmac-net/sre-catalog#131](https://github.com/pgmac-net/sre-catalog/issues/131) |

---

## Technical Details

### Environment

- **Host:** macro, physical Dell (i7-2600, 8 threads), Ubuntu 22.04. Not a cluster node
- **Plex:** 1.43.5.11079 → 1.43.6.11100 (18 Nov 19:35) → 1.43.6.11212 (24 Nov 18:46). Scheduled tasks 02:00-05:00
- **Check:** Nagios `Check system temperature`, NRPE `check_temps` `-w 75 -c 90`, `generic-service` (5 min interval, 3 attempts, flap detection on)
- **Disk:** WD5000AAKX, ~92.6k power-on hours, LUKS then LVM root; scheduler mq-deadline

### Key Error Signatures

```
SERVICE ALERT: macro;Check system temperature;CRITICAL;HARD;3;CRITICAL 91C
SERVICE FLAPPING ALERT: macro;Check system temperature;STARTED; Service appears to have started flapping (23.4% change >= 20.0% threshold)
[Butler/MusicAnalysis] Error decoding analysis input files (exit code: 69)
```

### The disk on macro (not part of the heat chains)

sda is a 10.5-year-old HDD holding everything on macro. On 27 November, from 10:20 to 16:30, it was 90-97% busy at 3-5 MB/s of small writes (await mostly 35-50 ms, against a baseline near 7 ms) with the CPU idle. The writer is unidentified. `ionice` would not have helped (mq-deadline). Other disk-bound bursts occurred on 21, 24, 25, 28, 29 and 30 November. Some match the 02:00 PostgreSQL backup and the Minecraft backups; the cause of the rest is unknown.

![macro sda on 27 Nov: 90-97% busy from 10:20 to 16:30 with writes of 2-5 MB/s and await 35-50 ms](img/2026-11-19-macro-cpu-overheat-plex-analysis/macro-io-27nov-disk-bound.svg)

*27 November, 08:00-19:00 AEST. Utilisation, writes, reads, await and iowait for sda. The episode begins at 10:20 and ends at 16:30. It caused no heat.*

![macro CPU Stats week view 22-30 Nov: iowait spikes nightly and on 27 Nov; CRITICAL crossed on 22-24 Nov and 27 Nov](img/2026-11-19-macro-cpu-overheat-plex-analysis/macro-cpustats-nagios.png)

*Nagios `CPU Stats` on macro (iowait warning 30%, critical 40%). The broad iowait block on 27 November is the episode above.*

`Load Average` alerted too, in the same windows; no separate graph is shown because it follows the same load.

### Catalog findings

- `host-macro` has a `plexweb` check, but Plex, the registry and the Samba DNS container belong to no catalog service.
- `monitoring` lists no runbook (unverified); one now exists.
- Nothing in the catalog gives macro's blast radius: the triage derived it by hand.
- Monitoring's temperature check covers macro but carries no escalation, fan or thermal metric.

All are in action item 8, except the monitoring check, which is in items 1 and 6.

### Evidence notes

- SAR: 15-30 November on the host, plus graphs above. Nagios: alert log back to July (`/opt/nagios/var/archives`).
- The nagiosgraph month view is not embedded: its averaging shows only that overnight peaks grew through weeks 44-47.
- `nagios-graph.sh` fails on macro itself (it needs SSH to macro); `chart.py nagios` produced the PNGs.

### Audit Log

`audit.py verify --incident incidents-110 --check-anchors`, run at the start of this review (the log itself is not reproduced here):

- **Records:** 232; hash chain intact; 56 timeline anchors checked, none mismatched; 1 self-reported record; 0 capture errors; no state-directory access; no leftover secrets. 5 approvals, 3 denials. No Tier 2 actions run.
- **Attempts that never completed:** 8. Two needed an approval that expired: `iotop` and `lsblk`. `nagios-graph.sh` failed on SSH. A `Read` of a graph, a `kube_read.py` pod list and a `grep` over a tool result did not finish. `incident.py set --phase Monitoring` did not finish, and the phase is not one the harness defines. A `Write` of a draft PIR was refused, because chat approvals cap a file write at 1,500 characters. None of them changed a system.
- **Mutating commands with no approval for that exact command:** 2 flagged, both harmless. One is a read-only `grep` whose pattern contained "ansible"; the other is the harness's own `timeline.py add`, whose long text defeats the parser. Every change to macro in this incident (Plex settings, the Plex upgrade, the cron line) was made by the responder by hand.
- **This review was not captured by the hook.** The terminal session that wrote it attached, but no records were added (cause not established; the installed plugin, 0.21.1, is older than the site requires, and the scripts used here came from a 0.28.0 checkout). Its mutating commands (issue creation, branch and push) were then self-reported, taking the log to 240 records (9 self-reported); `verify` then flags 3 more unapproved mutations, the review's own commits and pushes. An early, read-only directory listing of the harness state directory, with its output discarded, was also made by this session in error, before attaching.
- **The log is not yet committed.** `audit.py commit` failed because the triage it was promoted from (catalog-86) had already been committed, merged and cleared from local state ([pgmac-net/claude-plugins#75](https://github.com/pgmac-net/claude-plugins/issues/75)). The log is intact on the host; commit it after the fix.
- Mutation detection recognises common mutating commands, not every possible one.

---

## References

- GitHub Issue: [pgmac-net/incidents#110](https://github.com/pgmac-net/incidents/issues/110) — incident tracking issue
- GitHub Issue: [pgmac-net/homelabia#286](https://github.com/pgmac-net/homelabia/issues/286) — macro heat and iowait investigation, extended by this review
- Related incident: [2026-11-21 pvek8s rolling reboot](2026-11-21-pvek8s-rolling-reboot-jiva-moves-awx-secret-loss.md)
- Runbook (new): [macro CPU Over-Temperature](../runbooks/macro-cpu-overtemperature.md)

---

## Reviewers

- @pgmac
