# The reindex that will not stay stopped

Linux · 4 decisions · about 3 min

> **P2** · pager
>
> **search latency terrible - reindex running in business hours**
>
> search-reindex.service is rebuilding the whole index and eating the box. The last on-call ran `systemctl stop` and `systemctl disable` on it. Twice. It keeps coming back. Stop it for good without deleting unit files.

Decision 1 of 4. Choose, then open your choice.

**It keeps coming back after stop + disable. Where do you look first?**

<details>
<summary><b>A.</b> <code>grep -r reindex /etc/crontab /etc/cron.d</code></summary>

**Not this one.**

```console
$ grep -r reindex /etc/crontab /etc/cron.d
(no output)
```

Nothing in cron. On a systemd box a schedule is usually a timer - and status would have told you which.

</details>

<details>
<summary><b>B.</b> <code>systemctl status search-reindex --no-pager</code></summary>

**Best move.**

```console
$ systemctl status search-reindex --no-pager
● search-reindex.service - Search index full rebuild
     Loaded: loaded (/usr/lib/systemd/system/search-reindex.service; static)
     Active: active (running) since Tue 2026-09-22 20:00:03 UTC; 1s ago
 Invocation: 1ffaf58ff2a9615e2c4849ff2e6fd377
TriggeredBy: ● search-reindex.timer
   Main PID: 17385 (search-reindex)
      Tasks: 2 (limit: 4583)
     Memory: 5.1M (peak: 5.1M)
        CPU: 3ms
     CGroup: /system.slice/search-reindex.service
...
Sep 22 19:56:03 oncall-lab systemd[1]: search-reindex.service: Deactivated successfully.
Sep 22 20:00:03 oncall-lab systemd[1]: Started search-reindex.service - Search index full rebuild.
Sep 22 20:00:03 oncall-lab search-reindex[17385]: reindex: full rebuild of the search index started
```

status has a TriggeredBy: line - it names what starts the unit. That is the whole mystery in one line.

</details>

<details>
<summary><b>C.</b> <code>journalctl -u search-reindex --since "30 min ago" --no-pager</code></summary>

**Works, but there is a quicker move.**

```console
$ journalctl -u search-reindex --since "30 min ago" --no-pager
Sep 22 19:39:03 oncall-lab systemd[1]: Stopped search-reindex.service - Search index full rebuild.
Sep 22 19:45:03 oncall-lab systemd[1]: Started search-reindex.service - Search index full rebuild.
Sep 22 19:49:03 oncall-lab systemd[1]: Stopped search-reindex.service - Search index full rebuild.
Sep 22 19:50:03 oncall-lab systemd[1]: Started search-reindex.service - Search index full rebuild.
Sep 22 19:56:03 oncall-lab systemd[1]: search-reindex.service: Deactivated successfully.
Sep 22 20:00:03 oncall-lab systemd[1]: Started search-reindex.service - Search index full rebuild.
Sep 22 20:00:03 oncall-lab search-reindex[17385]: reindex: full rebuild of the search index started
```

The pattern (stopped, started again on a 5-minute mark) is a strong hint, but status names the trigger directly.

</details>

<details>
<summary><b>D.</b> <code>sudo systemctl restart search-reindex</code></summary>

**Not this one.**

That starts another full rebuild - the exact thing hurting latency.

</details>

<details>
<summary><b>Decision 2 of 4</b>: open it when you have found the best move</summary>

**`TriggeredBy: search-reindex.timer`. What do you check?**

<details>
<summary><b>A.</b> <code>systemctl list-timers --no-pager</code><br><code>systemctl cat search-reindex.timer</code></summary>

**Best move.**

```console
$ systemctl list-timers --no-pager
NEXT                             LEFT LAST                              PASSED UNIT                         ACTIVATES
Tue 2026-09-22 20:05:00 UTC  4min 54s Tue 2026-09-22 20:00:00 UTC       5s ago search-reindex.timer         search-reindex.service
Wed 2026-09-23 00:00:00 UTC  3h 59min -                                      - logrotate.timer              logrotate.service
Wed 2026-09-23 00:00:00 UTC  3h 59min -                                      - dpkg-db-backup.timer         dpkg-db-backup.service
Wed 2026-09-23 06:48:43 UTC 10h 48min -                                      - apt-daily-upgrade.timer      apt-daily-upgrade.service
Wed 2026-09-23 08:34:04 UTC 12h 33min Tue 2026-09-22 17:44:00 UTC 2h 16min ago motd-news.timer              motd-news.service
Wed 2026-09-23 09:45:21 UTC 13h 45min -                                      - man-db.timer                 man-db.service
Wed 2026-09-23 16:14:09 UTC 20h 14min Tue 2026-09-22 18:00:00 UTC    2h 5s ago apt-daily.timer              apt-daily.service
Wed 2026-09-23 17:58:00 UTC 21h 57min Tue 2026-09-22 17:58:00 UTC  2h 2min ago systemd-tmpfiles-clean.timer systemd-tmpfiles-clean.service
Sun 2026-09-27 03:22:28 UTC     4d 7h -                                      - e2scrub_all.timer            e2scrub_all.service
Mon 2026-09-28 01:19:30 UTC     5d 5h -                                      - fstrim.timer                 fstrim.service

10 timers listed.
Pass --all to see loaded but inactive timers, too.

$ systemctl cat search-reindex.timer
# /usr/lib/systemd/system/search-reindex.timer
[Unit]
Description=Search index rebuild schedule

[Timer]
# TODO(search team): this should be 02:00, not every 5 minutes
OnCalendar=*:0/5
Persistent=true

[Install]
WantedBy=timers.target
```

`list-timers` shows when it fires next, `systemctl cat` shows the schedule: OnCalendar=\*:0/5 - every 5 minutes, with a TODO saying it should be 02:00.

</details>

<details>
<summary><b>B.</b> <code>sudo systemctl disable search-reindex</code></summary>

**Not this one.**

```console
$ sudo systemctl disable search-reindex
The unit files have no installation config (WantedBy=, RequiredBy=, UpheldBy=,
Also=, or Alias= settings in the [Install] section, and DefaultInstance= for
template units). This means they are not meant to be enabled or disabled using systemctl.

Possible reasons for having these kinds of units are:
• A unit may be statically enabled by being symlinked from another unit's
  .wants/, .requires/, or .upholds/ directory.
• A unit's purpose may be to act as a helper for some other unit which has
  a requirement dependency on it.
• A unit may be started when needed via activation (socket, path, timer,
  D-Bus, udev, scripted systemctl call, ...).
• In case of template units, the unit is meant to be enabled with some
  instance name specified.
```

The service is static (no \[Install\]): disable does nothing to it, and says so. That is why the last on-call failed twice.

</details>

<details>
<summary><b>C.</b> <code>systemctl status search-reindex.timer --no-pager</code></summary>

**Works, but there is a quicker move.**

```console
$ systemctl status search-reindex.timer --no-pager
● search-reindex.timer - Search index rebuild schedule
     Loaded: loaded (/usr/lib/systemd/system/search-reindex.timer; enabled; preset: enabled)
     Active: active (waiting) since Tue 2026-09-22 20:00:03 UTC; 1s ago
    Trigger: Tue 2026-09-22 20:05:00 UTC; 4min 55s left
   Triggers: ● search-reindex.service

Sep 22 20:00:03 oncall-lab systemd[1]: Started search-reindex.timer - Search index rebuild schedule.
```

Shows the timer is active and its next trigger - but not the schedule line itself.

</details>

</details>

<details>
<summary><b>Decision 3 of 4</b>: open it when you have found the best move</summary>

**Stop it now and at boot - without deleting anyone's unit files.**

<details>
<summary><b>A.</b> <code>sudo kill -9 $(systemctl show -p MainPID --value search-reindex)</code></summary>

**Not this one.**

Kills this run; the timer starts the next one in under five minutes.

</details>

<details>
<summary><b>B.</b> <code>sudo systemctl disable --now search-reindex.timer</code><br><code>sudo systemctl stop search-reindex</code></summary>

**Best move.**

```console
$ sudo systemctl disable --now search-reindex.timer
Removed '/etc/systemd/system/timers.target.wants/search-reindex.timer'.

$ sudo systemctl stop search-reindex
```

`disable --now` on the TIMER stops the trigger and removes its boot link; then stop the run in progress.

</details>

<details>
<summary><b>C.</b> <code>sudo rm /usr/lib/systemd/system/search-reindex.timer</code></summary>

**Not this one.**

Deleting a package's unit file is exactly what you were asked not to do - and a package update would bring it back.

</details>

</details>

<details>
<summary><b>Decision 4 of 4</b>: open it when you have found the best move</summary>

**Prove it stays down past the next 5-minute mark.**

<details>
<summary><b>A.</b> <code>sudo systemctl start search-reindex.timer</code></summary>

**Not this one.**

That re-arms the trigger you just removed.

</details>

<details>
<summary><b>B.</b> <code>systemctl list-timers --all --no-pager | grep reindex</code><br><code>systemctl is-active search-reindex search-reindex.timer</code></summary>

**Best move.**

```console
$ systemctl list-timers --all --no-pager | grep reindex
-                                   - Tue 2026-09-22 20:00:00 UTC       5s ago search-reindex.timer         search-reindex.service

$ systemctl is-active search-reindex search-reindex.timer
inactive
inactive
```

No NEXT on the timer any more, and both units inactive.

</details>

<details>
<summary><b>C.</b> <code>systemctl status search-reindex --no-pager | head -3</code></summary>

**Works, but there is a quicker move.**

```console
$ systemctl status search-reindex --no-pager | head -3
○ search-reindex.service - Search index full rebuild
     Loaded: loaded (/usr/lib/systemd/system/search-reindex.service; static)
     Active: inactive (dead) since Tue 2026-09-22 20:00:05 UTC; 100ms ago
```

Shows the service is inactive right now - not that nothing will start it again.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** search-reindex.timer (OnCalendar=\*:0/5) started the static service every 5 minutes. Disabling a static service does nothing; the timer was the thing to stop.

**The fix.** `sudo systemctl disable --now search-reindex.timer`, stop the running rebuild, check list-timers.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/the-reindex-that-will-not-stay-stopped/?utm_source=github&utm_campaign=repo)
