---
tags:
  - runbook
  - macro
  - nagios
  - temperature
  - plex
---

# macro CPU Over-Temperature

**Service:** monitoring (Nagios on macro)
**First observed:** 2026-11-19 (chronic WARNINGs earlier)
**PIR:** [macro CPU Overheating — Plex Overnight Analysis, Thin Cooling Headroom and Suppressed Alerts](../incidents/2026-11-19-macro-cpu-overheat-plex-analysis.md)

---

## Symptom

- Nagios `Check system temperature` on macro is WARNING (75C or more) or CRITICAL (90C or more), usually between 02:40 and 05:30 AEST, swinging across the 90C line.
- The check shows as **flapping**. Nagios then sends **no notification** for further CRITICALs, so silence does not mean it has cooled. Look at the check itself.
- `CPU Stats` and `Load Average` on macro may alert with it (iowait, CPU user and system time).
- macro hosts Nagios, so a thermal shutdown (trip 98C) stops monitoring for everything.

Daytime spikes can also be Plex's credits scanner (the likely cause of the 24 November 14:06 CRITICAL). A high iowait with a cool CPU and an idle process list is a different problem (disk-bound; see pgmac-net/homelabia#286).

---

## Root Cause

macro's cooling has little margin: the package reaches 90-92C when the CPU averages 37-51% busy for more than a few minutes. Plex's overnight maintenance (02:00-05:00) and its library-scan analysis can supply that load, and nothing limits Plex's CPU. `nice` and `ionice` do not lower the heat: an idle host gives a niced job all the CPU, and sda uses mq-deadline, which ignores `ionice -c3`.

---

## Recovery

### 1. Confirm it and find out what is running

Run on macro (the host running Nagios).

```bash
# Package temperature: high 80C, crit 98C
sensors | grep "Package id 0"

# Overnight and current CPU by mode. Look at %user, %nice AND %system together
LC_ALL=C sar -u -f /var/log/sysstat/sa$(date +%d) -s 02:00:00

# What is using the CPU right now
top -b -n1 -o %CPU | head -25

# Did Plex change recently? Compare with the onset
zgrep -h plexmediaserver /var/log/dpkg.log* | grep -E ' (install|upgrade) '

# Plex scanners and Butler tasks by log time (Credits, Deep Analysis, MusicAnalysis)
ls -la --time-style=long-iso "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/" | grep -E 'Scanner|Transcoder'
grep -hE 'Butler' "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/"Plex\ Media\ Server*.log | tail -20
# → in this incident: "Butler/MusicAnalysis" in the hour around 02:00, nothing after 24 Nov
```

If the load is Plex, use step 2. If it is another process, find its owner; do not stop it blindly. Stopping Plex, or a backup, is a responder's decision.

### 2. Lower the load (Plex)

In Plex: Settings → Scheduled Tasks, turn off **Perform extensive media analysis during maintenance** and **Upgrade media analysis during maintenance**. Settings → Library, set **Analyze audio tracks for loudness** and **Analyze audio tracks for sonic features** to **Never**. Takes effect at the next maintenance window.

Turn settings back on one per night, checking each the next morning, to find which one was responsible.

### 3. If it is still climbing

1. Above 95C, or if Nagios becomes unreachable: a responder stops Plex. `sudo systemctl stop plexmediaserver` ends the load. It interrupts playback. **This was not done in the incident that produced this runbook**, so treat it as untested; start it again after the host cools.
2. Below that: the load ends by itself. Every night in the incident cooled between 05:00 and 06:30.

Do not rely on `nice` or `ionice` as the fix.

---

## Verification

```bash
sensors | grep "Package id 0"
# → +50C to +55C idle

# Overnight, next morning
LC_ALL=C sar -u -f /var/log/sysstat/sa$(date +%d) -s 02:40:00 -e 05:30:00
# → user + nice + system under ~7% at every sample

# No temperature alerts since the fix (Nagios log on macro)
# (nagios.log is today only; add archives/nagios-MM-DD-YYYY-00.log for earlier days)
docker exec nagios4 sh -c 'grep -hE "SERVICE ALERT: macro;Check system temperature;(WARNING|CRITICAL)" /opt/nagios/var/nagios.log'
# → (empty)
```

The check should show OK and not flapping in Nagios. One cool night is not enough: wait for the whole maintenance window to pass.

---

## References

- PIR: [macro CPU Overheating](../incidents/2026-11-19-macro-cpu-overheat-plex-analysis.md)
- Issue: [pgmac-net/nagios-config#75](https://github.com/pgmac-net/nagios-config/issues/75) — notify on CRITICAL while flapping
- Issue: [pgmac-net/homelabia#400](https://github.com/pgmac-net/homelabia/issues/400) — cap Plex CPU
- Issue: [pgmac-net/homelabia#399](https://github.com/pgmac-net/homelabia/issues/399) — cooling
