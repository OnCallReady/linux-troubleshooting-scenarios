# Load 14, CPU doing nothing

Linux · 5 decisions · about 4 min

> **P2** · pager
>
> **oncall-lab load average > 14 on 2 cores**
>
> Everyone assumes the box is out of CPU and wants to resize it. Check that before anyone does.

Decision 1 of 5. Choose, then open your choice.

**Load 14 on a 2-core box. Is it really CPU?**

<details>
<summary><b>A.</b> <code>sudo renice -n 19 -p 1210</code></summary>

**Not this one.**

Lowering java's priority when the CPU is idle changes nothing - nothing is competing for it.

</details>

<details>
<summary><b>B.</b> <code>free -h</code></summary>

**Not this one.**

```console
$ free -h
               total        used        free      shared  buff/cache   available
Mem:           5.8Gi       1.4Gi       2.0Gi       4.1Mi       2.8Gi       4.4Gi
Swap:          4.0Gi        12Mi       4.0Gi
```

Memory is not the question here: the load is high and the CPU idle. Look at the CPU breakdown.

</details>

<details>
<summary><b>C.</b> <code>ps -eo pid,user,pcpu,comm --sort=-pcpu | head -5</code></summary>

**Works, but there is a quicker move.**

```console
$ ps -eo pid,user,pcpu,comm --sort=-pcpu | head -5
    PID USER     %CPU COMMAND
   1210 appuser   1.3 java
      1 root      0.0 systemd
      2 root      0.0 kthreadd
      3 root      0.0 pool_workqueue_
```

Shows nobody is burning CPU, but not what the load is made of. top shows the wa column too.

</details>

<details>
<summary><b>D.</b> <code>uptime</code><br><code>nproc</code><br><code>top</code></summary>

**Best move.**

```console
$ uptime
 20:00:04 up  2:17,  1 user,  load average: 14.28, 14.09, 13.43

$ nproc
2

$ top
top - 20:00:04 up 2:17,  1 user,  load average: 14.28, 14.09, 13.43
Tasks:  59 total,   1 running,  58 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.7 us,  0.3 sy,  0.0 ni, 27.6 id, 71.4 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   5925.1 total,   2002.0 free,   1458.9 used,   2865.2 buff/cache
MiB Swap:   4096.0 total,   4083.7 free,     12.3 used.   4466.1 avail Mem
...
```

Load 14 on 2 cores - but top says us 0.7, sy 0.3 and wa 71: the CPUs are idle, tasks are waiting on I/O.

</details>

<details>
<summary><b>Decision 2 of 5</b>: open it when you have found the best move</summary>

**Idle CPU, high load. Which processes count in the load without using CPU?**

<details>
<summary><b>A.</b> <code>ps -eo pid,stat,comm --sort=stat | grep -c " D "</code><br><code>ps aux | awk '$8 ~ /^D/ {print $2, $8, $11}' | head -4</code></summary>

**Best move.**

```console
$ ps -eo pid,stat,comm --sort=stat | grep -c " D "
14

$ ps aux | awk '$8 ~ /^D/ {print $2, $8, $11}' | head -4
17385 D /usr/local/bin/backup-sync
17386 D /usr/local/bin/backup-sync
17387 D /usr/local/bin/backup-sync
17388 D /usr/local/bin/backup-sync
```

Load counts R (running) AND D (uninterruptible sleep). 14 processes in D: twelve backup-sync, an rsync and a dd.

</details>

<details>
<summary><b>B.</b> <code>ps aux | grep backup</code></summary>

**Works, but there is a quicker move.**

```console
$ ps aux | grep backup
appuser    17385  0.0  0.1   21600   8400 ?        D    19:13   0:00 /usr/local/bin/backup-sync --src /data/app --dst /mnt/backup/shard-0 --checksum
appuser    17386  0.0  0.1   21600   8440 ?        D    19:13   0:00 /usr/local/bin/backup-sync --src /data/app --dst /mnt/backup/shard-1 --checksum
appuser    17387  0.0  0.1   21600   8480 ?        D    19:13   0:00 /usr/local/bin/backup-sync --src /data/app --dst /mnt/backup/shard-2 --checksum
appuser    17388  0.0  0.1   21600   8520 ?        D    19:13   0:00 /usr/local/bin/backup-sync --src /data/app --dst /mnt/backup/shard-3 --checksum
appuser    17389  0.0  0.1   21600   8560 ?        D    19:13   0:00 /usr/local/bin/backup-sync --src /data/app --dst /mnt/backup/shard-4 --checksum
appuser    17390  0.0  0.1   21600   8600 ?        D    19:13   0:00 /usr/local/bin/backup-sync --src /data/app --dst /mnt/backup/shard-5 --checksum
appuser    17391  0.0  0.1   21600   8640 ?        D    19:13   0:00 /usr/local/bin/backup-sync --src /data/app --dst /mnt/backup/shard-6 --checksum
appuser    17392  0.0  0.1   21600   8680 ?        D    19:13   0:00 /usr/local/bin/backup-sync --src /data/app --dst /mnt/backup/shard-7 --checksum
appuser    17393  0.0  0.1   21600   8720 ?        D    19:13   0:00 /usr/local/bin/backup-sync --src /data/app --dst /mnt/backup/shard-8 --checksum
appuser    17394  0.0  0.1   21600   8760 ?        D    19:13   0:00 /usr/local/bin/backup-sync --src /data/app --dst /mnt/backup/shard-9 --checksum
appuser    17395  0.0  0.1   21600   8800 ?        D    19:13   0:00 /usr/local/bin/backup-sync --src /data/app --dst /mnt/backup/shard-10 --checksum
appuser    17396  0.0  0.1   21600   8840 ?        D    19:13   0:00 /usr/local/bin/backup-sync --src /data/app --dst /mnt/backup/shard-11 --checksum
appuser    17397  0.0  0.1   14800   5200 ?        D    19:13   0:00 /usr/bin/rsync -a --fsync /srv/ops/ /mnt/backup/ops/
root       17398  0.0  0.1   14800   6100 ?        D    19:13   0:00 /usr/bin/dd if=/dev/vdb1 of=/mnt/backup/data-vdb1.img bs=4M conv=fsync
```

Finds the processes if you already suspect backup-sync; filtering on STAT D finds them without a guess.

</details>

<details>
<summary><b>C.</b> <code>ps -eo stat | grep -c Z</code></summary>

**Not this one.**

```console
$ ps -eo stat | grep -c Z
0
```

Zombies do not add to the load average - they are already dead. D-state processes do.

</details>

</details>

<details>
<summary><b>Decision 3 of 5</b>: open it when you have found the best move</summary>

**14 processes in D, twelve of them backup-sync. Someone says "just kill -9 them". Prove whether that works.**

<details>
<summary><b>A.</b> <code>sudo systemctl restart backup-sync</code></summary>

**Not this one.**

```console
$ sudo systemctl restart backup-sync
Failed to restart backup-sync.service: Unit backup-sync.service not found.
```

There is no such unit - and even if they were a service, systemd can only send the same signals.

</details>

<details>
<summary><b>B.</b> <code>sudo kill -9 $(pgrep -o backup-sync)</code><br><code>ps -o pid,stat,comm -p $(pgrep -o backup-sync)</code></summary>

**Best move.**

```console
$ sudo kill -9 $(pgrep -o backup-sync)

$ ps -o pid,stat,comm -p $(pgrep -o backup-sync)
    PID STAT COMMAND
  17385 D    backup-sync
```

SIGKILL is queued but not delivered: a process in D does not see signals until the kernel call it waits in returns.

</details>

<details>
<summary><b>C.</b> <code>sudo reboot</code></summary>

**Not this one.**

A reboot can hang on the same stuck I/O, and you still would not know the cause.

</details>

</details>

<details>
<summary><b>Decision 4 of 5</b>: open it when you have found the best move</summary>

**Still D after SIGKILL. What are they waiting for?**

<details>
<summary><b>A.</b> <code>cat /proc/$(pgrep -o backup-sync)/wchan; echo</code><br><code>sudo cat /proc/$(pgrep -o backup-sync)/stack</code></summary>

**Best move.**

```console
$ cat /proc/$(pgrep -o backup-sync)/wchan; echo
folio_wait_bit_common

$ sudo cat /proc/$(pgrep -o backup-sync)/stack
[<0>] folio_wait_bit_common+0x13c/0x340
[<0>] folio_wait_writeback+0x2c/0x90
[<0>] __filemap_fdatawait_range+0x8c/0x120
[<0>] file_write_and_wait_range+0x88/0xb0
[<0>] nfs_file_fsync+0x9c/0x1d0 [nfs]
[<0>] vfs_fsync_range+0x4c/0xa0
[<0>] __arm64_sys_fsync+0x3c/0x70
[<0>] invoke_syscall+0x50/0x120
[<0>] el0_svc_common.constprop.0+0x48/0xf0
[<0>] do_el0_svc+0x24/0x38
[<0>] el0_svc+0x38/0x110
[<0>] el0t_64_sync_handler+0x100/0x130
[<0>] el0t_64_sync+0x190/0x198
```

wchan = the kernel function it sleeps in; the stack shows fsync -> nfs_file_fsync -> waiting for writeback: writes stuck on NFS.

</details>

<details>
<summary><b>B.</b> <code>dmesg | tail -3</code></summary>

**Not this one.**

```console
$ dmesg | tail -3
dmesg: read kernel buffer failed: Operation not permitted
```

dmesg needs root on Ubuntu (Operation not permitted). And the process's own stack answers the question.

</details>

<details>
<summary><b>C.</b> <code>sudo lsof -p $(pgrep -o backup-sync)</code></summary>

**Works, but there is a quicker move.**

```console
$ sudo lsof -p $(pgrep -o backup-sync)
COMMAND     PID USER    FD  TYPE DEVICE  SIZE/OFF    NODE NAME
backup-sy 17385 appuser cwd DIR  252,0       4096       2 /
backup-sy 17385 appuser rtd DIR  252,0       4096       2 /
backup-sy 17385 appuser txt REG  252,0    1301497 1317385 /usr/local/bin/backup-sync
backup-sy 17385 appuser 0u  CHR  1,3          0t0       5 /dev/null
backup-sy 17385 appuser 1u  CHR  1,3          0t0       5 /dev/null
backup-sy 17385 appuser 2u  CHR  1,3          0t0       5 /dev/null
backup-sy 17385 appuser 4w  REG  0,52   268435456 2200004 /mnt/backup/shard-0/orders.dat (10.0.30.14:/export/backup)
```

Fd 4 is a file on the NFS mount: a good clue. The stack names the wait itself (and lsof can hang too when a mount is dead).

</details>

</details>

<details>
<summary><b>Decision 5 of 5</b>: open it when you have found the best move</summary>

**nfs_file_fsync in the stack. Confirm it from the kernel's side.**

<details>
<summary><b>A.</b> <code>findmnt -t nfs,nfs4</code></summary>

**Works, but there is a quicker move.**

```console
$ findmnt -t nfs,nfs4
TARGET      SOURCE                    FSTYPE OPTIONS
/mnt/backup 10.0.30.14:/export/backup nfs4   rw,relatime,vers=4.2,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=600,retrans=2,sec=sys,c…
```

Shows the NFS mount and its server, not that the server stopped answering.

</details>

<details>
<summary><b>B.</b> <code>journalctl -k --no-pager | grep -i nfs | tail -3</code></summary>

**Best move.**

```console
$ journalctl -k --no-pager | grep -i nfs | tail -3
Sep 22 19:14:03 oncall-lab kernel: nfs: server 10.0.30.14 not responding, still trying
Sep 22 19:17:03 oncall-lab kernel: nfs: server 10.0.30.14 not responding, still trying
Sep 22 19:19:03 oncall-lab kernel: nfs: server 10.0.30.14 not responding, still trying
```

The kernel log says it: nfs: server 10.0.30.14 not responding, still trying. The fix is the NFS server, not this box.

</details>

<details>
<summary><b>C.</b> <code>sudo systemctl restart nfs-client.target</code></summary>

**Not this one.**

Restarting the client does not wake processes stuck on a hard mount: they wait until the server answers.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** NFS server 10.0.30.14 stopped responding; 14 processes that write to it (12 backup-sync, an rsync, a dd) sit in D (uninterruptible) waiting for writeback, and D counts in the load. The CPU was idle all along.

**The fix.** Nothing to kill: get the NFS server back (or the mount fixed); the processes resume when the I/O completes.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/load-14-cpu-doing-nothing/?utm_source=github&utm_campaign=repo)
