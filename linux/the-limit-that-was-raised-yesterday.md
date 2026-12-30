# The limit that was raised yesterday

Linux · 5 decisions · about 4 min

> **P2** · pager
>
> **search-indexer crash-looping: Too many open files**
>
> Yesterday's ticket says LimitNOFILE was raised to 65536 and "verified". Two people swear the setting is there. The indexer still dies.

Decision 1 of 5. Choose, then open your choice.

**Crash loop with Too many open files. First command?**

<details>
<summary><b>A.</b> <code>ulimit -n</code></summary>

**Not this one.**

```console
$ ulimit -n
1024
```

That is your shell's limit. A service gets its limits from systemd, not from your login.

</details>

<details>
<summary><b>B.</b> <code>journalctl -u search-indexer -n 12 --no-pager</code></summary>

**Works, but there is a quicker move.**

```console
$ journalctl -u search-indexer -n 12 --no-pager
Sep 22 20:00:03 oncall-lab systemd[1]: Started search-indexer.service - Search indexer.
Sep 22 20:00:03 oncall-lab search-indexer[17385]: indexer: starting, open files limit 1024
Sep 22 20:00:03 oncall-lab search-indexer[17385]: indexer: error: Too many open files (limit 1024, needs at least 4096)
Sep 22 20:00:03 oncall-lab systemd[1]: search-indexer.service: Main process exited, code=exited, status=1/FAILURE
Sep 22 20:00:03 oncall-lab systemd[1]: search-indexer.service: Failed with result 'exit-code'.
```

The same lines, minus the state. Fine as a first move.

</details>

<details>
<summary><b>C.</b> <code>systemctl status search-indexer --no-pager</code></summary>

**Best move.**

```console
$ systemctl status search-indexer --no-pager
● search-indexer.service - Search indexer
     Loaded: loaded (/etc/systemd/system/search-indexer.service; disabled; preset: enabled)
     Active: activating (auto-restart) (Result: exit-code) since Tue 2026-09-22 20:00:03 UTC; 1s ago
 Invocation: a09fb82c12d31293eb7729abaf99b062
    Process: 17385 ExecStart=/usr/local/bin/search-indexer (code=exited, status=1/FAILURE)
   Main PID: 17385 (code=exited, status=1/FAILURE)
        CPU: 7ms

Sep 22 20:00:03 oncall-lab systemd[1]: Started search-indexer.service - Search indexer.
Sep 22 20:00:03 oncall-lab search-indexer[17385]: indexer: starting, open files limit 1024
Sep 22 20:00:03 oncall-lab search-indexer[17385]: indexer: error: Too many open files (limit 1024, needs at least 4096)
Sep 22 20:00:03 oncall-lab systemd[1]: search-indexer.service: Main process exited, code=exited, status=1/FAILURE
Sep 22 20:00:03 oncall-lab systemd[1]: search-indexer.service: Failed with result 'exit-code'.
```

status: activating (auto-restart), and the last lines say it: open files limit 1024, needs 4096.

</details>

<details>
<summary><b>Decision 2 of 5</b>: open it when you have found the best move</summary>

**The process saw 1024. What does systemd actually load for this unit?**

<details>
<summary><b>A.</b> <code>sudo cat /usr/lib/systemd/system/search-indexer.service</code></summary>

**Not this one.**

```console
$ sudo cat /usr/lib/systemd/system/search-indexer.service
[Unit]
Description=Search indexer
After=network-online.target

[Service]
User=appuser
ExecStart=/usr/local/bin/search-indexer
Restart=on-failure
RestartSec=5
LimitNOFILE=65536
```

That is the file the two people read. It is shadowed by the copy in /etc - systemd never reads it.

</details>

<details>
<summary><b>B.</b> <code>systemctl cat search-indexer</code></summary>

**Best move.**

```console
$ systemctl cat search-indexer
# /etc/systemd/system/search-indexer.service
[Unit]
Description=Search indexer
After=network-online.target

[Service]
User=appuser
ExecStart=/usr/local/bin/search-indexer
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

`systemctl cat` prints every file systemd merged, with its path. Only the unit file - no drop-in, no LimitNOFILE.

</details>

<details>
<summary><b>C.</b> <code>sudo systemctl restart search-indexer</code></summary>

**Not this one.**

```console
$ sudo systemctl restart search-indexer
(no output)
```

Restarting with the same configuration gives the same limit.

</details>

</details>

<details>
<summary><b>Decision 3 of 5</b>: open it when you have found the best move</summary>

**No LimitNOFILE in what systemd merged. Why not?**

<details>
<summary><b>A.</b> <code>sudo systemctl daemon-reload</code></summary>

**Not this one.**

```console
$ sudo systemctl daemon-reload
(no output)
```

Nothing to reload: systemd already read everything it will accept. A file without .conf stays ignored.

</details>

<details>
<summary><b>B.</b> <code>systemctl show -p LimitNOFILE,LimitNOFILESoft search-indexer</code><br><code>ls -l /etc/systemd/system/search-indexer.service.d/ /usr/lib/systemd/system/search-indexer.service</code></summary>

**Best move.**

```console
$ systemctl show -p LimitNOFILE,LimitNOFILESoft search-indexer
LimitNOFILE=524288
LimitNOFILESoft=1024

$ ls -l /etc/systemd/system/search-indexer.service.d/ /usr/lib/systemd/system/search-indexer.service
-rw-r--r-- 1 root root 176 Sep 22 20:00 /usr/lib/systemd/system/search-indexer.service

/etc/systemd/system/search-indexer.service.d/:
total 4
-rw-r--r-- 1 root root 28 Sep 22 20:00 limits
```

`show` gives the effective soft limit (1024); `ls -l` shows a drop-in named `limits` - without .conf, so systemd ignores it - and a vendor file shadowed by /etc.

</details>

<details>
<summary><b>C.</b> <code>grep -r LimitNOFILE /etc/systemd/system/</code></summary>

**Works, but there is a quicker move.**

```console
$ grep -r LimitNOFILE /etc/systemd/system/
/etc/systemd/system/orders.service:LimitNOFILE=1024
/etc/systemd/system/search-indexer.service.d/limits:LimitNOFILE=65536
```

Finds the file with the setting, but not why systemd skips it. The name is the bug.

</details>

</details>

<details>
<summary><b>Decision 4 of 5</b>: open it when you have found the best move</summary>

**Fix it properly.**

<details>
<summary><b>A.</b> <code>sudo mv /etc/systemd/system/search-indexer.service.d/limits /etc/systemd/system/search-indexer.service.d/limits.conf</code><br><code>sudo systemctl daemon-reload</code><br><code>systemctl cat search-indexer | tail -4</code></summary>

**Best move.**

```console
$ sudo mv /etc/systemd/system/search-indexer.service.d/limits /etc/systemd/system/search-indexer.service.d/limits.conf

$ sudo systemctl daemon-reload

$ systemctl cat search-indexer | tail -4
# /etc/systemd/system/search-indexer.service.d/limits.conf
[Service]
LimitNOFILE=65536
```

Rename the drop-in to limits.conf, daemon-reload, and check `systemctl cat` now shows it merged.

</details>

<details>
<summary><b>B.</b> <code>sudo sed -i '/\[Service\]/a LimitNOFILE=65536' /usr/lib/systemd/system/search-indexer.service</code></summary>

**Not this one.**

Editing the vendor file again: /etc shadows it, and a package update overwrites it.

</details>

<details>
<summary><b>C.</b> <code>sudo systemctl edit search-indexer</code></summary>

**Works, but there is a quicker move.**

Creates a correct override.conf - works, but leaves the broken `limits` file to confuse the next person.

</details>

</details>

<details>
<summary><b>Decision 5 of 5</b>: open it when you have found the best move</summary>

**The unit says 65536. Is the running indexer using it?**

<details>
<summary><b>A.</b> <code>ulimit -Hn</code></summary>

**Not this one.**

```console
$ ulimit -Hn
524288
```

Your shell again - says nothing about the service.

</details>

<details>
<summary><b>B.</b> <code>systemctl show -p LimitNOFILE --value search-indexer</code></summary>

**Works, but there is a quicker move.**

```console
$ systemctl show -p LimitNOFILE --value search-indexer
65536
```

That is the configuration, not the process. Before a restart the old process still has 1024.

</details>

<details>
<summary><b>C.</b> <code>sudo systemctl restart search-indexer</code><br><code>grep "Max open files" /proc/$(systemctl show -p MainPID --value search-indexer)/limits</code></summary>

**Best move.**

```console
$ sudo systemctl restart search-indexer

$ grep "Max open files" /proc/$(systemctl show -p MainPID --value search-indexer)/limits
Max open files            65536                65536                files
```

Limits apply when a process starts: restart, then read the live process's /proc/PID/limits.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** The drop-in was named `limits` (no .conf), so systemd ignored it; the other "fix" edited /usr/lib, which the /etc copy shadows.

**The fix.** Rename to limits.conf, daemon-reload, restart, verify in /proc/PID/limits.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/the-limit-that-was-raised-yesterday/?utm_source=github&utm_campaign=repo)
