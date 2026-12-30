# Deleted the big log, the disk is still full

Linux · 4 decisions · about 3 min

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

---

[Play this incident in the browser](https://oncallready.dev/incidents/deleted-the-big-log-the-disk-is-still-full/?utm_source=github&utm_campaign=repo)
