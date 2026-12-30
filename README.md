# Linux incidents to practise on

You are on call. Read the alert, pick a command, open the fold to see what it prints.

## Deleted the big log, the disk is still full

> **P1** · pager, 20:00
>
> **/data still 100% full after deleting debug.log**
>
> The cleanup script has just deleted the biggest file on `/data`. The orders app still cannot write.

Decision 1 of 4. Choose, then open your choice.

**The big file is gone, the disk is still full. What do you compare?**

<details>
<summary><b>A.</b> <code>df -i /data</code></summary>

**Works, but there is a quicker move.**

```console
$ df -i /data
Filesystem      Inodes IUsed   IFree IUse% Mounted on
/dev/vdb1      3276800    17 3276783    1% /data
```

A good habit when writes fail. Here the inodes are fine.

</details>

<details>
<summary><b>B.</b> <code>df -h /data</code><br><code>sudo du -xsh /data</code></summary>

**Best move.**

```console
$ df -h /data
Filesystem      Size  Used Avail Use% Mounted on
/dev/vdb1        50G   49G     0 100% /data

$ sudo du -xsh /data
20K	/data
```

`df` says 49G used, `du` finds 20K. `df` counts blocks, `du` walks through names. So the space belongs to a file that has no name any more.

</details>

<details>
<summary><b>C.</b> <code>sudo find /data -type f -size +1G</code></summary>

**Not this one.**

```console
$ sudo find /data -type f -size +1G
(no output)
```

Nothing: find looks at names too, and this file has none.

</details>

<details>
<summary><b>Decision 2 of 4</b>: open it when you have found the best move</summary>

**Who still has the deleted file open?**

<details>
<summary><b>A.</b> <code>sudo lsof +L1 /data</code></summary>

**Works, but there is a quicker move.**

```console
$ sudo lsof +L1 /data
COMMAND     PID USER    FD TYPE DEVICE    SIZE/OFF NLINK NODE NAME
logwriter 17385 appuser 3w REG  253,17 50139587072     0 4268 /data/app/debug.log (deleted)
logwriter 17385 appuser 4w REG  253,17          43     1 4268 /data/app/app.log
```

Without `-a` lsof joins the two conditions with "or": the other open files on /data are in the list too. On a busy server that is a long one.

</details>

<details>
<summary><b>B.</b> <code>sudo lsof -a +L1 /data</code></summary>

**Best move.**

```console
$ sudo lsof -a +L1 /data
COMMAND     PID USER    FD TYPE DEVICE    SIZE/OFF NLINK NODE NAME
logwriter 17385 appuser 3w REG  253,17 50139587072     0 4268 /data/app/debug.log (deleted)
```

`+L1` = open files with fewer than one name. `-a` = "and": only on /data. logwriter holds it, NLINK 0, (deleted).

</details>

<details>
<summary><b>C.</b> <code>lsof -a +L1 /data</code></summary>

**Not this one.**

```console
$ lsof -a +L1 /data
(no output)
```

Empty, but that proves nothing: without sudo lsof shows only your own processes.

</details>

</details>

<details>
<summary><b>Decision 3 of 4</b>: open it when you have found the best move</summary>

**logwriter may be restarted. Get the space back.**

<details>
<summary><b>A.</b> <code>sudo systemctl restart logwriter</code><br><code>df -h /data</code><br><code>ls -l /data/app</code></summary>

**Best move.**

```console
$ sudo systemctl restart logwriter

$ df -h /data
Filesystem      Size  Used Avail Use% Mounted on
/dev/vdb1        50G  1.4G   47G   3% /data

$ ls -l /data/app
total 4
-rw-r--r-- 1 appuser appuser 43 Sep 14 17:43 app.log
-rw-r--r-- 1 appuser appuser  0 Sep 22 20:00 debug.log
```

The restart closes the old file, and its blocks are free. The program makes a new debug.log, with a name.

</details>

<details>
<summary><b>B.</b> <code>sudo touch /data/app/debug.log</code></summary>

**Not this one.**

A new, empty file with the old name. The program still has the deleted one open, and the space stays used.

</details>

<details>
<summary><b>C.</b> <code>sudo truncate -s 0 /proc/$(pgrep logwriter)/fd/3</code></summary>

**Works, but there is a quicker move.**

```console
$ sudo truncate -s 0 /proc/$(pgrep logwriter)/fd/3
(no output)
```

Empties the file through the process, without a restart. But the program goes on writing into a file without a name, which nobody can read.

</details>

</details>

<details>
<summary><b>Decision 4 of 4</b>: open it when you have found the best move</summary>

**The script runs again next week. Look at it and repair it.**

<details>
<summary><b>A.</b> Give the log to logrotate, with `copytruncate`</summary>

**Works, but there is a quicker move.**

The usual way in the long run: it copies the log, then empties it in place. A few lines can get lost between the two.

</details>

<details>
<summary><b>B.</b> <code>sudo systemctl disable --now clean-logs.timer</code></summary>

**Not this one.**

Then nobody empties the log, and the disk is full again.

</details>

<details>
<summary><b>C.</b> <code>cat /usr/local/sbin/clean-logs</code><br><code>sudo sed -i 's|rm -fv /data/app/debug.log|truncate -s 0 /data/app/debug.log|' /usr/local/sbin/clean-logs</code><br><code>sudo systemctl start clean-logs.service &amp;&amp; ls -l /data/app/debug.log</code><br><code>sudo lsof -a +L1 /data</code></summary>

**Best move.**

```console
$ cat /usr/local/sbin/clean-logs
#!/usr/bin/env bash
# weekly: the debug log grows for ever
set -eu
rm -fv /data/app/debug.log

$ sudo sed -i 's|rm -fv /data/app/debug.log|truncate -s 0 /data/app/debug.log|' /usr/local/sbin/clean-logs

$ sudo systemctl start clean-logs.service && ls -l /data/app/debug.log
-rw-r--r-- 1 appuser appuser 0 Sep 22 20:00 /data/app/debug.log

$ sudo lsof -a +L1 /data
```

`rm` on a log in use frees nothing. `truncate -s 0` empties the same file in place. After a run by hand no deleted file is open.

</details>

<details>
<summary><b>D.</b> <code>sudo tune2fs -m 0 /dev/vdb1</code></summary>

**Not this one.**

Gives away the reserve for root, 2.5G, once. The log grows on.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** The cleanup deleted `debug.log` with `rm` while logwriter still had it open. The name was gone, the data was not.

**The fix.** Restart logwriter. In the script, `truncate -s 0` instead of `rm`, or logrotate.

</details>

## What this is

20 Linux incidents like the one above, from a full disk to a service that will not start, each a Markdown file you can play here on GitHub. They come from OnCallReady, a site for practising on-call work. There are [more incidents on the site](https://oncallready.dev/incidents/?utm_source=github&utm_campaign=repo).

## Pick one

| Incident | The alert says | Decisions |
|---|---|---|
| [Who is hammering us](linux/who-is-hammering-us.md) | API 5xx rate up | 3 |
| [Deleted the big log, the disk is still full](linux/deleted-the-big-log-the-disk-is-still-full.md) | /data still 100% full after deleting debug.log | 4 |
| [Inventory will not come up after the deploy](linux/inventory-will-not-come-up-after-the-deploy.md) | inventory has not served a request since the deploy | 4 |
| [P99 doubled after the right-sizing](linux/p99-doubled-after-the-right-sizing.md) | checkout p99 450 ms (180 ms yesterday) | 4 |
| [The nightly purge deleted the wrong files](linux/the-nightly-purge-deleted-the-wrong-files.md) | purge.sh deleted week-old files from its own directory | 4 |
| [The reindex that will not stay stopped](linux/the-reindex-that-will-not-stay-stopped.md) | search latency terrible - reindex running in business hours | 4 |
| [30% system time, and top shows nothing](linux/30-system-time-and-top-shows-nothing.md) | 45% CPU, 30% of it system time | 5 |
| [Ledger died during the config cleanup](linux/ledger-died-during-the-config-cleanup.md) | ledger.service down after the config cleanup | 5 |
| [Load 14, CPU doing nothing](linux/load-14-cpu-doing-nothing.md) | oncall-lab load average > 14 on 2 cores | 5 |
| [No space left on device, but df shows free space](linux/no-space-left-on-device-but-df-shows-free-space.md) | shop: open /srv/cache/pages/page\_new: No space left on device | 5 |
| [Node NotReady](linux/node-notready.md) | Node oncall-lab NotReady | 5 |
| [Payments restarts every few minutes with 137](linux/payments-restarts-every-few-minutes-with-137.md) | payments keeps restarting, exit 137 | 5 |
| [report.service will not start](linux/report-service-will-not-start.md) | report.service has never started | 5 |
| [ship.sh reported success and shipped nothing](linux/ship-sh-reported-success-and-shipped-nothing.md) | ship.sh reported success and shipped nothing | 5 |
| [Slow, but the CPUs are idle](linux/slow-but-the-cpus-are-idle.md) | orders-api p99 > 2 s | 5 |
| [The box is sluggish](linux/the-box-is-sluggish.md) | oncall-lab sluggish, orders latency up | 5 |
| [The limit that was raised yesterday](linux/the-limit-that-was-raised-yesterday.md) | search-indexer crash-looping: Too many open files | 5 |
| [The OOM killer shot the wrong process](linux/the-oom-killer-shot-the-wrong-process.md) | orders dropped every request and restarted (oom-kill) | 5 |
| [Writes failing at 3am](linux/writes-failing-at-3am.md) | batch job: No space left on device on /data/uploads | 5 |
| [403 on the finance reports](linux/403-on-the-finance-reports.md) | 403 Forbidden on every reports link | 6 |

## How to use it

**Alone.** Decide before you open a fold, and say why. A wrong choice is worth opening too: it shows what the command prints, or why nobody should run it.

**For an interview.** Read only the alert and say aloud what you would check first, second and third. Then compare with the decisions. The last fold is the short version of the answer: root cause and fix.

**As a team game day.** One person has the file open and reads the alert. The others say what they run, and the reader reads out the output. Stop at the root cause and ask: which of our alerts would have shown this, and who could have fixed it at night?

## Where the outputs come from

The outputs were recorded from a simulated server, not from a real machine. Names, addresses and people are made up. Long outputs are shortened with `...`. The command `report` (it writes down a finding) exists only in the simulator.

Try commands on a machine that you may break, never first on a server that people use.

## What is open and what is not

Open to read, share and adapt: the texts in this repository, under [CC BY-NC-SA 4.0](LICENSE). The licence covers the texts, with the commands and outputs in them: name the source, no commercial use, and what you make from them has the same licence.

Not open: the simulator that printed the outputs. Its code is not in this repository. The site also has a course with a paid plan; nothing in this repository needs it.

## Something is wrong?

Open an issue with the file, the decision and a source: a man page, the documentation or your own terminal, with the version. [CONTRIBUTING.md](CONTRIBUTING.md) has the details.

---

To name the source, write: "OnCallReady, oncallready.dev, CC BY-NC-SA 4.0".
