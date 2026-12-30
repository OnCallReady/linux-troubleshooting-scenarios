# 30% system time, and top shows nothing

Linux · 5 decisions · about 4 min

> **P3** · CPU alert, 20:00
>
> **45% CPU, 30% of it system time**
>
> top lists nothing above 3%. The load is low. Something is burning CPU in a way top cannot see.

Decision 1 of 5. Choose, then open your choice.

**High system time, no process to blame. First?**

<details>
<summary><b>A.</b> <code>mpstat 1 3</code><br><code>vmstat 1 3</code></summary>

**Best move.**

```console
$ mpstat 1 3
Linux 7.0.0-31-generic (oncall-lab) 	09/22/26 	_aarch64_	(2 CPU)

20:00:07     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
20:00:08     all   14.29    0.00   28.96    0.00    0.00    0.02    0.00    0.00    0.00   56.73
20:00:09     all   15.58    0.00   28.65    0.00    0.00    0.02    0.00    0.00    0.00   55.75
20:00:10     all   14.77    0.00   31.51    0.00    0.00    0.02    0.00    0.00    0.00   53.70
Average:     all   14.88    0.00   29.71    0.00    0.00    0.02    0.00    0.00    0.00   55.39

$ vmstat 1 3
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st gu
 1  0  12544 2141044  88020 2845980    0    0    32    32  150  230  4  7 89  0  0  0
 1  0  12544 2141044  88020 2845980    0    0     1    32  257 2535 15 30 55  0  0  0
 1  0  12544 2141044  88020 2845980    0    0     1    28  257 2426 15 30 55  0  0  0
```

mpstat: %sys \~30 on both CPUs; vmstat: thousands of context switches. Kernel work spread thin - typical of processes starting and exiting.

</details>

<details>
<summary><b>B.</b> <code>pidstat 1 3</code></summary>

**Works, but there is a quicker move.**

```console
$ pidstat 1 3
Linux 7.0.0-31-generic (oncall-lab) 	09/22/26 	_aarch64_	(2 CPU)

20:00:04      UID       PID    %usr %system  %guest   %wait    %CPU   CPU  Command
20:00:05     1001      1210    1.10    0.15    0.00    0.00    1.26     1  java
20:00:05        0     17385    1.48    1.46    0.00    0.00    2.94     0  disk-alert.sh

20:00:05      UID       PID    %usr %system  %guest   %wait    %CPU   CPU  Command
20:00:06     1001      1210    1.12    0.15    0.00    0.00    1.27     1  java
20:00:06        0     17385    1.48    1.45    0.00    0.00    2.92     0  disk-alert.sh

...
Average:      UID       PID    %usr %system  %guest   %wait    %CPU   CPU  Command
Average:     1001      1210    1.11    0.15    0.00    0.00    1.26     -  java
Average:        0     17385    1.49    1.46    0.00    0.00    2.95     -  disk-alert.sh
```

Samples processes that live long enough to be seen: the culprits live milliseconds and never show.

</details>

<details>
<summary><b>C.</b> Reboot the box</summary>

**Not this one.**

The service that causes it starts again at boot. You learn nothing and lose the evidence.

</details>

<details>
<summary><b>Decision 2 of 5</b>: open it when you have found the best move</summary>

**Kernel time, many switches, nothing in top. What catches short-lived processes?**

<details>
<summary><b>A.</b> <code>top -b -n 1 | head -15</code></summary>

**Not this one.**

```console
$ top -b -n 1 | head -15
top - 20:00:14 up 2:17,  1 user,  load average: 0.87, 0.87, 0.77
Tasks:  46 total,   1 running,  45 sleeping,   0 stopped,   0 zombie
%Cpu(s): 15.3 us, 27.9 sy,  0.0 ni, 56.8 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   5925.1 total,   2090.9 free,   1370.1 used,   2865.2 buff/cache
MiB Swap:   4096.0 total,   4083.7 free,     12.3 used.   4555.0 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  17385 root      20   0    8900   3800   1140 S   3.0   0.1   0:00.34 disk-alert.sh
   1210 appuser   20   0 3404344 610964 183288 S   1.3  10.1   1:47.02 java
    415 root      20   0   81300  27100   8132 S   0.0   0.4   0:01.64 multipathd
...
      1 root      20   0   22400  12800   3840 S   0.0   0.2   0:01.64 systemd
    531 systemd-  20   0   37800  12600   3780 S   0.0   0.2   0:01.64 systemd-resolve
   1509 root      20   0   17800  11200   3360 S   0.0   0.2   0:00.78 sshd-session
```

Same as before: top samples, and these processes exit between two samples.

</details>

<details>
<summary><b>B.</b> <code>sudo execsnoop-bpfcc</code></summary>

**Best move.**

```console
$ sudo execsnoop-bpfcc
COMM             PID     PPID    RET ARGS
df               21840   17385     0 /usr/bin/df -P
awk              21841   17385     0 /usr/bin/awk NR>1 {print $5, $6}
tr               21842   17385     0 /usr/bin/tr -d %
df               21844   17385     0 /usr/bin/df -P
awk              21845   17385     0 /usr/bin/awk NR>1 {print $5, $6}
tr               21846   17385     0 /usr/bin/tr -d %
df               21848   17385     0 /usr/bin/df -P
awk              21849   17385     0 /usr/bin/awk NR>1 {print $5, $6}
tr               21850   17385     0 /usr/bin/tr -d %
...
awk              22597   17385     0 /usr/bin/awk NR>1 {print $5, $6}
tr               22598   17385     0 /usr/bin/tr -d %
^C
```

execsnoop logs every exec: df, awk and tr \~95 times a second each - and all with the same PPID.

</details>

<details>
<summary><b>C.</b> <code>sudo syscount-bpfcc -P</code></summary>

**Works, but there is a quicker move.**

```console
$ sudo syscount-bpfcc -P
Tracing syscalls, printing top 10... Ctrl+C to quit.
^C[20:00:14]
PID    COMM               COUNT
17385  disk-alert.sh       3257
1210   java                 393
1302   logwriter             49
21006  [unknown]             44
21003  [unknown]             44
21000  [unknown]             44
20997  [unknown]             44
...
20988  [unknown]             44

Detaching...
```

Shows heavy system call traffic, but per long-lived process: the forks themselves still hide.

</details>

</details>

<details>
<summary><b>Decision 3 of 5</b>: open it when you have found the best move</summary>

**Same PPID every time. Who is it?**

<details>
<summary><b>A.</b> Kill the df processes</summary>

**Not this one.**

Each one lives milliseconds; the loop starts the next immediately.

</details>

<details>
<summary><b>B.</b> <code>ps -o pid,cmd -p $(pgrep -f disk-alert.sh)</code><br><code>cat /usr/local/bin/disk-alert.sh</code></summary>

**Best move.**

```console
$ ps -o pid,cmd -p $(pgrep -f disk-alert.sh)
    PID CMD
  17385 /bin/bash /usr/local/bin/disk-alert.sh

$ cat /usr/local/bin/disk-alert.sh
#!/bin/bash
# disk-alert: page if any filesystem is over 90% (temporary, added during the outage)
while true; do
  df -P | awk 'NR>1 {print $5, $6}' | tr -d '%' | while read -r pct mnt; do
    [ "$pct" -gt 90 ] && logger -t disk-alert "$mnt is ${pct}% full"
  done
done
```

The parent is /usr/local/bin/disk-alert.sh: a while true loop running df | awk | tr with no sleep - it forks as fast as the CPU allows.

</details>

<details>
<summary><b>C.</b> <code>pstree -p | head -20</code></summary>

**Works, but there is a quicker move.**

```console
$ pstree -p | head -20
systemd(1)─┬─systemd-journal(352)
           ├─systemd-udevd(398)
           ├─multipathd(415)
           ├─systemd-network(523)
           ├─systemd-resolve(531)
           ├─systemd-timesyn(538)
           ├─cron(600)
           ├─dbus-daemon(604)
           ├─polkitd(611)
           ├─systemd-logind(615)
...
           ├─logwriter(1302)
           ├─systemd(1521)───(sd-pam)(1522)
           └─disk-alert.sh(17385)
```

Shows the tree, but the children come and go; reading the script tells you why.

</details>

</details>

<details>
<summary><b>Decision 4 of 5</b>: open it when you have found the best move</summary>

**A monitoring loop without a sleep. Fix it.**

<details>
<summary><b>A.</b> Stop the unit</summary>

**Works, but there is a quicker move.**

Stops the burn at once, but the disk check is gone too. Fine as a first move, then fix the loop.

</details>

<details>
<summary><b>B.</b> renice the script</summary>

**Not this one.**

A nicer loop still forks hundreds of times a second whenever a CPU is free: the waste stays.

</details>

<details>
<summary><b>C.</b> <code>sudo sed -i 's/^done$/  sleep 60\ndone/' /usr/local/bin/disk-alert.sh</code><br><code>sudo systemctl restart disk-alert</code><br><code>mpstat 1 3</code></summary>

**Best move.**

```console
$ sudo sed -i 's/^done$/  sleep 60\ndone/' /usr/local/bin/disk-alert.sh

$ sudo systemctl restart disk-alert

$ mpstat 1 3
Linux 7.0.0-31-generic (oncall-lab) 	09/22/26 	_aarch64_	(2 CPU)

20:00:17     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
20:00:18     all    0.99    0.00    0.42    0.00    0.00    0.02    0.00    0.00    0.00   98.57
20:00:19     all    1.01    0.00    0.42    0.00    0.00    0.02    0.00    0.00    0.00   98.55
20:00:20     all    0.99    0.00    0.42    0.00    0.00    0.02    0.00    0.00    0.00   98.57
Average:     all    1.00    0.00    0.42    0.00    0.00    0.02    0.00    0.00    0.00   98.56
```

One check a minute (sleep 60 in the loop), restart the unit, and mpstat shows the box idle again.

</details>

</details>

<details>
<summary><b>Decision 5 of 5</b>: open it when you have found the best move</summary>

**Write it down.**

<details>
<summary><b>A.</b> <code>report disk-alert.sh looped df, awk and tr without a sleep, about 300 forks a second, added sleep 60</code></summary>

**Best move.**

```console
$ report disk-alert.sh looped df, awk and tr without a sleep, about 300 forks a second, added sleep 60
Filed: disk-alert.sh looped df, awk and tr without a sleep, about 300 forks a second, added sleep 60
```

What it was, why it burned CPU, what you changed.

</details>

<details>
<summary><b>B.</b> <code>report fixed the cron job</code></summary>

**Works, but there is a quicker move.**

```console
$ report fixed the cron job
Filed: fixed the cron job
```

Closer - but which job, why it burned CPU and what changed are what the next person needs.

</details>

<details>
<summary><b>C.</b> <code>report high cpu</code></summary>

**Not this one.**

```console
$ report high cpu
Filed: high cpu
```

Says nothing the alert did not already say.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** disk-alert.sh ran df | awk | tr in a loop with no sleep: \~300 forks a second, kernel time for fork/exec/exit, invisible to top.

**The fix.** sleep 60 in the loop (or a timer unit), unit restarted; %sys back to normal.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/30-system-time-and-top-shows-nothing/?utm_source=github&utm_campaign=repo)
