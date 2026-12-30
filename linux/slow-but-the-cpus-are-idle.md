# Slow, but the CPUs are idle

Linux · 5 decisions · about 4 min

> **P2** · PagerDuty, 20:00
>
> **orders-api p99 > 2 s**
>
> The dashboard shows the box at 20% CPU. The developer on the bridge: "it can't be the server, it's idle". orders-api writes every order to /data (vdb).

Decision 1 of 5. Choose, then open your choice.

**p99 is bad and the CPUs look idle. First look?**

<details>
<summary><b>A.</b> <code>vmstat 1 5</code></summary>

**Best move.**

```console
$ vmstat 1 5
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st gu
 1  1  12544 2136124  88020 2845980    0    0    38  6398  150  230  1  1 96  2  0  0
 1  1  12544 2136124  88020 2845980    0    0     1 87059 13867 1730  5  5 56 34  0  0
 1  1  12544 2136124  88020 2845980    0    0     1 98882 13437 1699  5  6 57 32  0  0
 1  1  12544 2136124  88020 2845980    0    0     1 92087 13129 1777  5  6 55 34  0  0
 1  1  12544 2136124  88020 2845980    0    0     1 91068 12754 1775  5  5 57 33  0  0
```

vmstat in one line per second: wa \~30 and b = 1 say tasks wait for I/O. "Idle" CPUs include iowait - idle time with I/O outstanding.

</details>

<details>
<summary><b>B.</b> Restart orders-api</summary>

**Not this one.**

The API is the victim, not the cause: it comes back to the same slow disk, and you lose its in-flight requests.

</details>

<details>
<summary><b>C.</b> <code>top -b -n 1 | head -15</code></summary>

**Works, but there is a quicker move.**

```console
$ top -b -n 1 | head -15
top - 20:00:04 up 2:17,  1 user,  load average: 0.83, 0.74, 0.47
Tasks:  46 total,   1 running,  45 sleeping,   0 stopped,   0 zombie
%Cpu(s):  5.3 us,  5.4 sy,  0.0 ni, 55.8 id, 33.5 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   5925.1 total,   2086.1 free,   1374.9 used,   2865.2 buff/cache
MiB Swap:   4096.0 total,   4083.7 free,     12.3 used.   4550.2 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  17385 root      20   0   31200   9800   2940 D  18.0   0.2   0:00.27 rsync
   1210 appuser   20   0 3404344 610964 183288 S   1.3  10.1   1:46.89 java
    415 root      20   0   81300  27100   8132 S   0.0   0.4   0:01.64 multipathd
...
      1 root      20   0   22400  12800   3840 S   0.0   0.2   0:01.64 systemd
    531 systemd-  20   0   37800  12600   3780 S   0.0   0.2   0:01.64 systemd-resolve
   1509 root      20   0   17800  11200   3360 S   0.0   0.2   0:00.78 sshd-session
```

Shows wa in the %Cpu line too, and an rsync in state D. But it is one snapshot, and it does not say which disk is busy.

</details>

<details>
<summary><b>Decision 2 of 5</b>: open it when you have found the best move</summary>

**wa \~30, b = 1. Which resource?**

<details>
<summary><b>A.</b> <code>free -m</code></summary>

**Not this one.**

```console
$ free -m
               total        used        free      shared  buff/cache   available
Mem:            5925        1374        2086           4        2865        4550
Swap:           4095          12        4083
```

Memory is fine and nothing swaps (si/so were 0 in vmstat). It does not explain the iowait.

</details>

<details>
<summary><b>B.</b> <code>cat /proc/pressure/io</code></summary>

**Works, but there is a quicker move.**

```console
$ cat /proc/pressure/io
some avg10=34.76 avg60=35.71 avg300=30.25 total=216460400
full avg10=14.28 avg60=13.78 avg300=12.23 total=86501930
```

PSI confirms tasks stall on I/O - but not on which device.

</details>

<details>
<summary><b>C.</b> <code>iostat -xz 1 3</code></summary>

**Best move.**

```console
$ iostat -xz 1 3
...
avg-cpu:  %user   %nice %system %iowait  %steal   %idle
           4.97    0.00    5.67   30.90    0.00   58.46

Device            r/s     rkB/s   rrqm/s  %rrqm r_await rareq-sz     w/s     wkB/s   wrqm/s  %wrqm w_await wareq-sz     d/s     dkB/s   drqm/s  %drqm…
dm-0             0.05      0.56     0.00   0.00    0.66    11.32    1.57     26.75     0.28  15.25    1.01    17.09    0.00      0.00     0.00   0.00…
vda              0.05      0.55     0.00   0.00    0.51    12.10    1.49     23.73     0.27  15.25    0.88    15.94    0.00      0.00     0.00   0.00…
vdb              0.01      0.11     0.00   0.00    0.73     9.58 1580.13  99607.54   284.42  15.25   29.95    63.04    0.00      0.00     0.00   0.00…
vdc              0.01      0.10     0.00   0.00    0.61    10.08    0.05      0.35     0.00   0.00    0.94     7.20    0.00      0.00     0.00   0.00…
```

iostat -x per device: vdb gets \~1580 writes per second (w/s) and each one takes \~30 ms (w_await). A healthy virtual disk answers in 1-2 ms, as the other three do.

</details>

</details>

<details>
<summary><b>Decision 3 of 5</b>: open it when you have found the best move</summary>

**vdb is saturated by writes. Who writes?**

<details>
<summary><b>A.</b> <code>pidstat -d 1 3</code></summary>

**Works, but there is a quicker move.**

```console
$ pidstat -d 1 3
Linux 7.0.0-31-generic (oncall-lab) 	09/22/26 	_aarch64_	(2 CPU)

20:00:10      UID       PID   kB_rd/s   kB_wr/s kB_ccwr/s iodelay  Command

20:00:11      UID       PID   kB_rd/s   kB_wr/s kB_ccwr/s iodelay  Command

20:00:12      UID       PID   kB_rd/s   kB_wr/s kB_ccwr/s iodelay  Command

Average:      UID       PID   kB_rd/s   kB_wr/s kB_ccwr/s iodelay  Command
```

Without sudo pidstat -d hides other users' processes: it cannot read their /proc/PID/io. It shows nothing useful here.

</details>

<details>
<summary><b>B.</b> <code>sudo pidstat -d 1 3</code><br><code>systemctl status $(pgrep -x rsync) --no-pager | head -3</code></summary>

**Best move.**

```console
$ sudo pidstat -d 1 3
Linux 7.0.0-31-generic (oncall-lab) 	09/22/26 	_aarch64_	(2 CPU)

20:00:13      UID       PID   kB_rd/s   kB_wr/s kB_ccwr/s iodelay  Command
20:00:14        0       352      0.00     23.44      0.00       0  systemd-journal
20:00:14     1001      1302      0.00     90.77      0.00       0  logwriter
20:00:14        0     17385      0.00  83758.42      0.00       0  rsync

20:00:14      UID       PID   kB_rd/s   kB_wr/s kB_ccwr/s iodelay  Command
20:00:15        0       352      0.00     21.28      0.00       0  systemd-journal
20:00:15     1001      1302      0.00    106.71      0.00       0  logwriter
...
Average:        0       352      0.00     22.22      0.00       0  systemd-journal
Average:     1001      1302      0.00     97.21      0.00       0  logwriter
Average:        0     17385      0.00  90323.98      0.00       0  rsync

$ systemctl status $(pgrep -x rsync) --no-pager | head -3
● restore-reports.service - Restore the reports archive (one-off)
     Loaded: loaded (/etc/systemd/system/restore-reports.service; disabled; preset: enabled)
     Active: active (running) since Tue 2026-09-22 20:00:03 UTC; 13s ago
```

sudo pidstat -d names rsync at \~90 MB/s; systemctl status on its PID names the unit: restore-reports.service, a one-off restore.

</details>

<details>
<summary><b>C.</b> Install and run iotop</summary>

**Not this one.**

Would work - after an apt install on a box in trouble. pidstat -d is already there.

</details>

</details>

<details>
<summary><b>Decision 4 of 5</b>: open it when you have found the best move</summary>

**A one-off restore at peak time. What now?**

<details>
<summary><b>A.</b> <code>sudo biolatency-bpfcc -D 3 1</code><br><code>sudo systemctl stop restore-reports</code></summary>

**Best move.**

```console
$ sudo biolatency-bpfcc -D 3 1
...
disk = vdb
...
      4096 -> 8191       : 61       |*                                       |
      8192 -> 16383      : 604      |**************                          |
     16384 -> 32767      : 1684     |****************************************|
     32768 -> 65535      : 1613     |**************************************  |
     65536 -> 131071     : 447      |**********                              |
    131072 -> 262143     : 53       |*                                       |

$ sudo systemctl stop restore-reports
```

biolatency confirms what the API feels (writes to vdb take tens of ms), then stop the one-off job: it can run tonight.

</details>

<details>
<summary><b>B.</b> kill -9 rsync</summary>

**Not this one.**

systemd restarts it (Restart=always) and an rsync killed mid-file leaves a half-written file behind. Stop the unit.

</details>

<details>
<summary><b>C.</b> Cap the restore at 20 MB/s</summary>

**Works, but there is a quicker move.**

The right move for a job that must run now. This one is a one-off ticket: stopping it is simpler.

</details>

</details>

<details>
<summary><b>Decision 5 of 5</b>: open it when you have found the best move</summary>

**Stopped. Done?**

<details>
<summary><b>A.</b> <code>report vdb was saturated</code></summary>

**Works, but there is a quicker move.**

```console
$ report vdb was saturated
Filed: vdb was saturated
```

The symptom, not the cause: no process and no action - the next on-call cannot tell what was found or done.

</details>

<details>
<summary><b>B.</b> <code>iostat -xz 1 3</code><br><code>report vdb saturated by restore-reports.service, rsync writes, stopped, rerun tonight</code></summary>

**Best move.**

```console
$ iostat -xz 1 3
...
avg-cpu:  %user   %nice %system %iowait  %steal   %idle
           0.96    0.00    0.37    0.00    0.00   98.67

Device            r/s     rkB/s   rrqm/s  %rrqm r_await rareq-sz     w/s     wkB/s   wrqm/s  %wrqm w_await wareq-sz     d/s     dkB/s   drqm/s  %drqm…
dm-0             0.05      0.62     0.00   0.00    0.62    12.40    1.64     27.71     0.29  15.25    0.97    16.94    0.00      0.00     0.00   0.00…
vda              0.04      0.50     0.00   0.00    0.61    11.14    1.75     28.17     0.32  15.25    0.77    16.06    0.00      0.00     0.00   0.00…
vdb              0.01      0.10     0.00   0.00    0.76    10.94   38.31    447.10     6.90  15.25    1.30    11.67    0.00      0.00     0.00   0.00…
vdc              0.01      0.10     0.00   0.00    0.55     9.87    0.05      0.38     0.00   0.00    0.91     7.46    0.00      0.00     0.00   0.00…

$ report vdb saturated by restore-reports.service, rsync writes, stopped, rerun tonight
Filed: vdb saturated by restore-reports.service, rsync writes, stopped, rerun tonight
```

Check the fix: vdb is quiet again. Then the timeline entry: device, process, action.

</details>

<details>
<summary><b>C.</b> <code>report fixed</code></summary>

**Not this one.**

```console
$ report fixed
Filed: fixed
```

A report without the device, the process and what you did is not a timeline entry anyone can use later.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** restore-reports.service (rsync, a one-off restore) wrote \~90 MB/s to vdb at peak time; the API's small writes queued behind it (w_await \~30 ms) while the CPUs sat in iowait.

**The fix.** Stopped the one-off restore (run it tonight, or cap it with IOWriteBandwidthMax=); vdb latency back to normal.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/slow-but-the-cpus-are-idle/?utm_source=github&utm_campaign=repo)
