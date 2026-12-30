# Ledger died during the config cleanup

Linux · 5 decisions · about 4 min

> **P2** · pager
>
> **ledger.service down after the config cleanup**
>
> The monthly "clean up stale config" job has just run, then everything was restarted. ledger (settles payments, needs a database address) did not come back. Get it running with its configuration.

Decision 1 of 5. Choose, then open your choice.

**A unit that died right after a cleanup job. First command?**

<details>
<summary><b>A.</b> <code>sudo systemctl restart ledger</code></summary>

**Not this one.**

```console
$ sudo systemctl restart ledger
Job for ledger.service failed because of unavailable resources or another system error.
See "systemctl status ledger.service" and "journalctl -xeu ledger.service" for details.
```

It fails the same way: nothing changed since it last failed.

</details>

<details>
<summary><b>B.</b> <code>systemctl status ledger --no-pager</code></summary>

**Best move.**

```console
$ systemctl status ledger --no-pager
× ledger.service - Ledger settlement worker
     Loaded: loaded (/etc/systemd/system/ledger.service; disabled; preset: enabled)
     Active: failed (Result: resources) since Tue 2026-09-22 20:00:04 UTC; 100ms ago
 Invocation: e1d4640e975f52b6962d9dac883f6459

Sep 22 20:00:03 oncall-lab systemd[1]: ledger.service: Failed to load environment files: No such file or directory
Sep 22 20:00:03 oncall-lab systemd[1]: ledger.service: Failed to spawn 'start' task: No such file or directory
Sep 22 20:00:03 oncall-lab systemd[1]: ledger.service: Failed with result 'resources'.
Sep 22 20:00:03 oncall-lab systemd[1]: Failed to start ledger.service - Ledger settlement worker.
Sep 22 20:00:04 oncall-lab systemd[1]: ledger.service: Failed to load environment files: No such file or directory
Sep 22 20:00:04 oncall-lab systemd[1]: ledger.service: Failed to spawn 'start' task: No such file or directory
Sep 22 20:00:04 oncall-lab systemd[1]: ledger.service: Failed with result 'resources'.
Sep 22 20:00:04 oncall-lab systemd[1]: Failed to start ledger.service - Ledger settlement worker.
```

status: `failed (Result: resources)` and no Main PID - systemd itself gave up before starting the program.

</details>

<details>
<summary><b>C.</b> <code>journalctl -u ledger -n 20 --no-pager</code></summary>

**Works, but there is a quicker move.**

```console
$ journalctl -u ledger -n 20 --no-pager
Sep 22 20:00:03 oncall-lab systemd[1]: ledger.service: Failed to load environment files: No such file or directory
Sep 22 20:00:03 oncall-lab systemd[1]: ledger.service: Failed to spawn 'start' task: No such file or directory
Sep 22 20:00:03 oncall-lab systemd[1]: ledger.service: Failed with result 'resources'.
Sep 22 20:00:03 oncall-lab systemd[1]: Failed to start ledger.service - Ledger settlement worker.
```

Same error lines, but without the Result: resources that tells you systemd, not the app, failed.

</details>

<details>
<summary><b>Decision 2 of 5</b>: open it when you have found the best move</summary>

**"Failed to load environment files: No such file or directory". What next?**

<details>
<summary><b>A.</b> <code>systemctl cat ledger</code></summary>

**Best move.**

```console
$ systemctl cat ledger
# /etc/systemd/system/ledger.service
[Unit]
Description=Ledger settlement worker
After=network-online.target
Wants=network-online.target

[Service]
User=appuser
EnvironmentFile=/etc/ledger/ledger.env
ExecStart=/usr/local/bin/ledger
...

[Install]
WantedBy=multi-user.target
```

`systemctl cat` shows which file the unit reads: EnvironmentFile=/etc/ledger/ledger.env, without the - prefix, so it is required.

</details>

<details>
<summary><b>B.</b> <code>env | grep LEDGER</code></summary>

**Not this one.**

```console
$ env | grep LEDGER
(no output)
```

That is your shell's environment. The service never sees it, and it says nothing about the missing file.

</details>

<details>
<summary><b>C.</b> <code>sudo systemctl edit ledger</code></summary>

**Not this one.**

Changing the unit before you know what is missing - e.g. adding a - so it starts without its config - hides the problem.

</details>

</details>

<details>
<summary><b>Decision 3 of 5</b>: open it when you have found the best move</summary>

**The unit needs /etc/ledger/ledger.env. Is it there?**

<details>
<summary><b>A.</b> <code>sudo find / -name ledger.env 2&gt;/dev/null</code></summary>

**Not this one.**

```console
$ sudo find / -name ledger.env 2>/dev/null
(no output)
```

Searches the whole disk for the exact name - and finds nothing, because the file was renamed. Look in the directory the unit names.

</details>

<details>
<summary><b>B.</b> <code>ls -l /etc/ledger/</code></summary>

**Best move.**

```console
$ ls -l /etc/ledger/
total 8
-rw-r--r-- 1 root root  74 Sep 22 20:00 README
-rw------- 1 root root 104 Sep 22 20:00 ledger.env.2026-09-22.bak
```

The file was renamed to ledger.env.2026-09-22.bak by the cleanup job - archived, not deleted.

</details>

<details>
<summary><b>C.</b> <code>cat /etc/ledger/README</code></summary>

**Works, but there is a quicker move.**

```console
$ cat /etc/ledger/README
ledger reads its settings from /etc/ledger/ledger.env (EnvironmentFile=).
```

Context about the directory, but you still have to list it to see what happened to the file.

</details>

</details>

<details>
<summary><b>Decision 4 of 5</b>: open it when you have found the best move</summary>

**Put the configuration back and start ledger.**

<details>
<summary><b>A.</b> <code>sudo touch /etc/ledger/ledger.env &amp;&amp; sudo systemctl start ledger</code></summary>

**Not this one.**

It goes "active" with an empty config: no database address. Active is not working.

</details>

<details>
<summary><b>B.</b> sudo cp -a ledger.env.2026-09-22.bak ledger.env, reset-failed, start</summary>

**Best move.**

```console
$ sudo cp -a /etc/ledger/ledger.env.2026-09-22.bak /etc/ledger/ledger.env

$ sudo systemctl reset-failed ledger

$ sudo systemctl start ledger
```

Copy the backup into place with `cp -a` (keeps owner and mode 600), clear the failed state, start.

</details>

<details>
<summary><b>C.</b> <code>sudo mv /etc/ledger/ledger.env.2026-09-22.bak /etc/ledger/ledger.env</code></summary>

**Not this one.**

It works, but the backup is gone. `cp -a` restores the file and keeps the evidence.

</details>

</details>

<details>
<summary><b>Decision 5 of 5</b>: open it when you have found the best move</summary>

**It is active. Prove it has its settings.**

<details>
<summary><b>A.</b> <code>systemctl show -p Environment ledger</code></summary>

**Not this one.**

```console
$ systemctl show -p Environment ledger
Environment=
```

Environment= lists only inline Environment= lines; settings from an EnvironmentFile do not show there.

</details>

<details>
<summary><b>B.</b> <code>sudo cat /proc/$(systemctl show -p MainPID --value ledger)/environ | tr '\0' '\n' | grep LEDGER</code><br><code>journalctl -u ledger -n 3 --no-pager</code></summary>

**Best move.**

```console
$ sudo cat /proc/$(systemctl show -p MainPID --value ledger)/environ | tr '\0' '\n' | grep LEDGER
LEDGER_DB_URL=postgres://ledger@db-01.internal:5432/ledger
LEDGER_POOL_SIZE=20
LEDGER_REGION=westeurope

$ journalctl -u ledger -n 3 --no-pager
Sep 22 20:00:04 oncall-lab systemd[1]: Failed to start ledger.service - Ledger settlement worker.
Sep 22 20:00:05 oncall-lab systemd[1]: Started ledger.service - Ledger settlement worker.
Sep 22 20:00:05 oncall-lab ledger[17392]: ledger: connected to postgres://ledger@db-01.internal:5432/ledger, pool 20
```

/proc/PID/environ is what the running process really got; the journal shows it connected to the database.

</details>

<details>
<summary><b>C.</b> <code>systemctl status ledger --no-pager | head -3</code></summary>

**Works, but there is a quicker move.**

```console
$ systemctl status ledger --no-pager | head -3
● ledger.service - Ledger settlement worker
     Loaded: loaded (/etc/systemd/system/ledger.service; disabled; preset: enabled)
     Active: active (running) since Tue 2026-09-22 20:00:05 UTC; 100ms ago
```

Proves it is running, not that it is configured.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** The config-cleanup job renamed /etc/ledger/ledger.env to a .bak; the unit's EnvironmentFile (no - prefix) is required, so systemd refused to start it (Result: resources).

**The fix.** Restore the file with `cp -a` from the backup, reset-failed, start, and check /proc/PID/environ.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/ledger-died-during-the-config-cleanup/?utm_source=github&utm_campaign=repo)
