# P99 doubled after the right-sizing

Linux · 4 decisions · about 3 min

> **P3** · #checkout, 20:00
>
> **checkout p99 450 ms (180 ms yesterday)**
>
> Yesterday's change: "right-sized services to their average CPU". The box is mostly idle.

Decision 1 of 4. Choose, then open your choice.

**p99 up, box idle. Rule out the obvious first.**

<details>
<summary><b>A.</b> <code>vmstat 1 3</code></summary>

**Works, but there is a quicker move.**

```console
$ vmstat 1 3
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st gu
 1  0  12544 2104636  88020 2845980    0    0    36    32  150  230  2  1 97  0  0  0
 1  0  12544 2104636  88020 2845980    0    0     1    30  202 2169 17  5 78  0  0  0
 1  0  12544 2104636  88020 2845980    0    0     1    33  205 2130 16  5 79  0  0  0
```

r below the CPU count: nothing is fighting for a CPU. It cannot show the stalls themselves.

</details>

<details>
<summary><b>B.</b> <code>mpstat 1 3</code><br><code>sudo runqlat-bpfcc 3 1</code></summary>

**Best move.**

```console
$ mpstat 1 3
Linux 7.0.0-31-generic (oncall-lab) 	09/22/26 	_aarch64_	(2 CPU)

20:00:06     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
20:00:07     all   16.76    0.00    4.70    0.00    0.00    0.02    0.00    0.00    0.00   78.52
20:00:08     all   15.86    0.00    4.73    0.00    0.00    0.02    0.00    0.00    0.00   79.38
20:00:09     all   17.29    0.00    4.68    0.00    0.00    0.02    0.00    0.00    0.00   78.01
Average:     all   16.64    0.00    4.71    0.00    0.00    0.02    0.00    0.00    0.00   78.64

$ sudo runqlat-bpfcc 3 1
Tracing run queue latency... Hit Ctrl-C to end.

     usecs               : count     distribution
         0 -> 1          : 1        |                                        |
         2 -> 3          : 30       |**                                      |
         4 -> 7          : 119      |***********                             |
         8 -> 15         : 313      |******************************          |
        16 -> 31         : 415      |****************************************|
        32 -> 63         : 162      |***************                         |
        64 -> 127        : 22       |**                                      |
...
     16384 -> 32767      : 32       |***                                     |
     32768 -> 65535      : 78       |*******                                 |
     65536 -> 131071     : 9        |                                        |
```

mpstat: almost 80% idle. runqlat: most wakeups get a CPU in microseconds, plus a hump at tens of ms - waiting with idle CPUs is not contention. Not CPU saturation.

</details>

<details>
<summary><b>C.</b> Restart checkout</summary>

**Not this one.**

The limit is in the unit: it comes back with the same quota and the same stalls.

</details>

<details>
<summary><b>Decision 2 of 4</b>: open it when you have found the best move</summary>

**Idle box, no contention - yet threads wait tens of ms. What did the right-sizing change?**

<details>
<summary><b>A.</b> <code>top -b -n 1 | head -15</code></summary>

**Not this one.**

```console
$ top -b -n 1 | head -15
top - 20:00:12 up 2:17,  1 user,  load average: 0.41, 0.40, 0.31
Tasks:  46 total,   1 running,  45 sleeping,   0 stopped,   0 zombie
%Cpu(s): 16.7 us,  4.8 sy,  0.0 ni, 78.6 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   5925.1 total,   2055.3 free,   1405.7 used,   2865.2 buff/cache
MiB Swap:   4096.0 total,   4083.7 free,     12.3 used.   4519.4 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  17385 appuser   20   0  312400  48200  14460 S  40.0   0.8   0:03.84 checkout
   1210 appuser   20   0 3404344 610964 183288 S   1.3  10.1   1:47.00 java
    415 root      20   0   81300  27100   8132 S   0.0   0.4   0:01.64 multipathd
...
      1 root      20   0   22400  12800   3840 S   0.0   0.2   0:01.64 systemd
    531 systemd-  20   0   37800  12600   3780 S   0.0   0.2   0:01.64 systemd-resolve
   1509 root      20   0   17800  11200   3360 S   0.0   0.2   0:00.78 sshd-session
```

top shows a modest average CPU: exactly what hides throttling.

</details>

<details>
<summary><b>B.</b> <code>systemctl cat checkout</code></summary>

**Works, but there is a quicker move.**

```console
$ systemctl cat checkout
# /etc/systemd/system/checkout.service
[Unit]
Description=Checkout service
After=network.target

[Service]
ExecStart=/opt/shop/bin/checkout --workers 4
User=appuser
CPUQuota=40%
Restart=always

[Install]
WantedBy=multi-user.target
```

Shows the CPUQuota= line - but not that it bites. cpu.stat proves the throttling.

</details>

<details>
<summary><b>C.</b> <code>systemctl show checkout -p CPUQuotaPerSecUSec</code><br><code>cat /sys/fs/cgroup/system.slice/checkout.service/cpu.stat</code><br><code>cat /sys/fs/cgroup/system.slice/checkout.service/cpu.stat</code></summary>

**Best move.**

```console
$ systemctl show checkout -p CPUQuotaPerSecUSec
CPUQuotaPerSecUSec=400ms

$ cat /sys/fs/cgroup/system.slice/checkout.service/cpu.stat
usage_usec 3920000
user_usec 3057600
system_usec 862400
nice_usec 0
core_sched.force_idle_usec 0
nr_periods 98
nr_throttled 89
throttled_usec 4944444
nr_bursts 0
burst_usec 0

$ cat /sys/fs/cgroup/system.slice/checkout.service/cpu.stat
usage_usec 5160000
user_usec 4024800
system_usec 1135200
nice_usec 0
core_sched.force_idle_usec 0
nr_periods 129
nr_throttled 117
throttled_usec 6500000
nr_bursts 0
burst_usec 0
```

CPUQuota=40% on the unit, and cpu.stat read twice: nr_throttled grows every period. The service burns its quota early in each 100 ms and freezes.

</details>

</details>

<details>
<summary><b>Decision 3 of 4</b>: open it when you have found the best move</summary>

**Throttled under a quota sized to the average. Fix it.**

<details>
<summary><b>A.</b> Remove the quota entirely</summary>

**Works, but there is a quicker move.**

Also fixes it; use CPUWeight= if checkout must still yield to other services under contention.

</details>

<details>
<summary><b>B.</b> <code>sudo systemctl set-property checkout.service CPUQuota=200%</code></summary>

**Best move.**

```console
$ sudo systemctl set-property checkout.service CPUQuota=200%
(no output)
```

Raise the ceiling above the peak (200%), or remove it and use CPUWeight= for sharing.

</details>

<details>
<summary><b>C.</b> Raise CPUWeight</summary>

**Not this one.**

Weight only matters under contention; the box is idle and the quota still freezes checkout every period.

</details>

</details>

<details>
<summary><b>Decision 4 of 4</b>: open it when you have found the best move</summary>

**Close it out.**

<details>
<summary><b>A.</b> <code>report checkout tail latency fixed</code></summary>

**Works, but there is a quicker move.**

```console
$ report checkout tail latency fixed
Filed: checkout tail latency fixed
```

True, but it hides the cause the next service will hit too.

</details>

<details>
<summary><b>B.</b> <code>report checkout slow, restarted</code></summary>

**Not this one.**

```console
$ report checkout slow, restarted
Filed: checkout slow, restarted
```

Nothing was restarted, and it hides the real cause from the people who will right-size the next service.

</details>

<details>
<summary><b>C.</b> <code>report checkout throttled by CPUQuota=40 percent from the right-sizing, below its peak, raised to 200 percent</code></summary>

**Best move.**

```console
$ report checkout throttled by CPUQuota=40 percent from the right-sizing, below its peak, raised to 200 percent
Filed: checkout throttled by CPUQuota=40 percent from the right-sizing, below its peak, raised to 200 percent
```

The cause is the change, not the service: say so, so the right-sizing gets fixed everywhere.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** Yesterday's right-sizing set CPUQuota=40% on checkout, below its peak: the cgroup was throttled every 100 ms period, so p99 doubled while the box stayed idle.

**The fix.** CPUQuota raised to 200% (size limits to the peak, or use weights); nr_throttled stops growing.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/p99-doubled-after-the-right-sizing/?utm_source=github&utm_campaign=repo)
