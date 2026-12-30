# Payments restarts every few minutes with 137

Linux · 5 decisions · about 4 min

> **P2** · pager
>
> **payments keeps restarting, exit 137**
>
> A Java service. Someone set both -Xmx1g and MemoryMax=1G "so they match". It never finishes a settlement batch.

Decision 1 of 5. Choose, then open your choice.

**Restarts with 137. First command?**

<details>
<summary><b>A.</b> <code>systemctl show -p NRestarts payments</code></summary>

**Works, but there is a quicker move.**

```console
$ systemctl show -p NRestarts payments
NRestarts=10
```

Proves it keeps restarting, not why.

</details>

<details>
<summary><b>B.</b> <code>sudo systemctl restart payments</code></summary>

**Not this one.**

It restarts itself already; one more restart dies the same way - and buries the log lines you need.

</details>

<details>
<summary><b>C.</b> <code>systemctl status payments --no-pager | head -6</code><br><code>journalctl -u payments --no-pager -n 12</code></summary>

**Best move.**

```console
$ systemctl status payments --no-pager | head -6
● payments.service - Payments settlement service
     Loaded: loaded (/etc/systemd/system/payments.service; disabled; preset: enabled)
     Active: active (running) since Tue 2026-09-22 20:02:33 UTC; 1s ago
 Invocation: 43d4d72875483927ea110ed920117786
   Main PID: 17410 (java)
      Tasks: 55 (limit: 4583)

$ journalctl -u payments --no-pager -n 12
Sep 22 20:02:18 oncall-lab systemd[1]: Started payments.service - Payments settlement service.
Sep 22 20:02:25 oncall-lab java[17407]: Started PaymentsApplication in 6.93 seconds (process running for 7.4)
Sep 22 20:02:28 oncall-lab systemd[1]: payments.service: A process of this unit has been killed by the OOM killer.
Sep 22 20:02:28 oncall-lab systemd[1]: payments.service: Main process exited, code=killed, status=9/KILL
Sep 22 20:02:28 oncall-lab systemd[1]: payments.service: Failed with result 'oom-kill'.
Sep 22 20:02:33 oncall-lab systemd[1]: payments.service: Scheduled restart job, restart counter is at 10.
Sep 22 20:02:33 oncall-lab systemd[1]: Stopped payments.service - Payments settlement service.
Sep 22 20:02:33 oncall-lab java[17410]: 2026-09-22T20:02:33.000Z  INFO 17410 --- [payments] [           main] lab.payments.PaymentsApplication       …
Sep 22 20:02:33 oncall-lab java[17410]: 2026-09-22T20:02:33.000Z  INFO 17410 --- [payments] [           main] lab.payments.PaymentsApplication       …
Sep 22 20:02:33 oncall-lab java[17410]: Starting PaymentsApplication using Java 21.0.12.1 with PID 17410 (/opt/app/payments.jar started by appuser in…
Sep 22 20:02:33 oncall-lab java[17410]: JVM heap max: 1024M, container limit: 1024M
Sep 22 20:02:33 oncall-lab systemd[1]: Started payments.service - Payments settlement service.
```

status looks healthy - but it started a moment ago. The journal says why: killed by the OOM killer, status=9/KILL (137 = 128 + 9), result oom-kill, and the restart counter.

</details>

<details>
<summary><b>Decision 2 of 5</b>: open it when you have found the best move</summary>

**The OOM killer, result oom-kill. The host running out, or the service's own limit?**

<details>
<summary><b>A.</b> <code>sudo dmesg -T | grep -i oom</code></summary>

**Works, but there is a quicker move.**

```console
$ sudo dmesg -T | grep -i oom
[Tue Sep 22 18:23:00 2026] python3 invoked oom-killer: gfp_mask=0x140dca(GFP_HIGHUSER_MOVABLE|__GFP_COMP|__GFP_ZERO), order=0, oom_score_adj=0
[Tue Sep 22 18:23:00 2026] oom-kill:constraint=CONSTRAINT_NONE,nodemask=(null),cpuset=/,mems_allowed=0,global_oom,task_memcg=/user.slice/user-1001.sl…
[Tue Sep 22 18:23:00 2026] Out of memory: Killed process 2211 (python3) total-vm:5410244kB, anon-rss:5102336kB, file-rss:1280kB, shmem-rss:0kB, UID:1…
[Tue Sep 22 20:00:13 2026] java invoked oom-killer: gfp_mask=0xcc0(GFP_KERNEL), order=0, oom_score_adj=0
[Tue Sep 22 20:00:13 2026] oom-kill:constraint=CONSTRAINT_MEMCG,nodemask=(null),cpuset=/,mems_allowed=0,oom_memcg=/system.slice/payments.service,task…
[Tue Sep 22 20:00:13 2026] Memory cgroup out of memory: Killed process 17385 (java) total-vm:3891072kB, anon-rss:1026576kB, file-rss:22000kB, shmem-r…
[Tue Sep 22 20:00:28 2026] java invoked oom-killer: gfp_mask=0xcc0(GFP_KERNEL), order=0, oom_score_adj=0
[Tue Sep 22 20:00:28 2026] oom-kill:constraint=CONSTRAINT_MEMCG,nodemask=(null),cpuset=/,mems_allowed=0,oom_memcg=/system.slice/payments.service,task…
[Tue Sep 22 20:00:28 2026] Memory cgroup out of memory: Killed process 17387 (java) total-vm:3891072kB, anon-rss:1026576kB, file-rss:22000kB, shmem-r…
[Tue Sep 22 20:00:43 2026] java invoked oom-killer: gfp_mask=0xcc0(GFP_KERNEL), order=0, oom_score_adj=0
...
[Tue Sep 22 20:02:28 2026] java invoked oom-killer: gfp_mask=0xcc0(GFP_KERNEL), order=0, oom_score_adj=0
[Tue Sep 22 20:02:28 2026] oom-kill:constraint=CONSTRAINT_MEMCG,nodemask=(null),cpuset=/,mems_allowed=0,oom_memcg=/system.slice/payments.service,task…
[Tue Sep 22 20:02:28 2026] Memory cgroup out of memory: Killed process 17407 (java) total-vm:3891072kB, anon-rss:1026576kB, file-rss:22000kB, shmem-r…
```

The same kernel messages with readable times, more lines to scan.

</details>

<details>
<summary><b>B.</b> <code>journalctl -k --no-pager | tail -5</code></summary>

**Best move.**

```console
$ journalctl -k --no-pager | tail -5
Sep 22 20:02:13 oncall-lab kernel: Memory cgroup out of memory: Killed process 17405 (java) total-vm:3891072kB, anon-rss:1026576kB, file-rss:22000kB,…
Sep 22 20:02:28 oncall-lab kernel: java invoked oom-killer: gfp_mask=0xcc0(GFP_KERNEL), order=0, oom_score_adj=0
Sep 22 20:02:28 oncall-lab kernel: memory: usage 1048576kB, limit 1048576kB, failcnt 47
Sep 22 20:02:28 oncall-lab kernel: oom-kill:constraint=CONSTRAINT_MEMCG,nodemask=(null),cpuset=/,mems_allowed=0,oom_memcg=/system.slice/payments.serv…
Sep 22 20:02:28 oncall-lab kernel: Memory cgroup out of memory: Killed process 17407 (java) total-vm:3891072kB, anon-rss:1026576kB, file-rss:22000kB,…
```

The kernel log names the constraint: CONSTRAINT_MEMCG, oom_memcg=/system.slice/payments.service - the cgroup limit, not the host.

</details>

<details>
<summary><b>C.</b> <code>free -h</code></summary>

**Not this one.**

```console
$ free -h
               total        used        free      shared  buff/cache   available
Mem:           5.8Gi       1.5Gi       1.8Gi       4.1Mi       2.8Gi       4.3Gi
Swap:          4.0Gi        12Mi       4.0Gi
```

The host has plenty available. A cgroup OOM happens inside a limit, whatever the host has.

</details>

</details>

<details>
<summary><b>Decision 3 of 5</b>: open it when you have found the best move</summary>

**A cgroup OOM in payments.service. Compare the two numbers.**

<details>
<summary><b>A.</b> <code>systemctl cat payments</code><br><code>cat /sys/fs/cgroup/system.slice/payments.service/memory.max</code></summary>

**Best move.**

```console
$ systemctl cat payments
# /etc/systemd/system/payments.service
[Unit]
Description=Payments settlement service
After=network-online.target
Wants=network-online.target

[Service]
User=appuser
WorkingDirectory=/opt/app
ExecStart=/usr/bin/java -Xmx1g -jar /opt/app/payments.jar
...

[Install]
WantedBy=multi-user.target

$ cat /sys/fs/cgroup/system.slice/payments.service/memory.max
1073741824
```

-Xmx1g and MemoryMax=1G (1073741824): the heap alone may fill the whole limit, and a JVM is much more than its heap.

</details>

<details>
<summary><b>B.</b> <code>cat /sys/fs/cgroup/memory.max</code></summary>

**Not this one.**

```console
$ cat /sys/fs/cgroup/memory.max
cat: /sys/fs/cgroup/memory.max: No such file or directory
```

On the host the root cgroup has no memory.max. The service's own is under system.slice/payments.service/.

</details>

<details>
<summary><b>C.</b> <code>systemctl show -p MemoryMax payments</code></summary>

**Works, but there is a quicker move.**

```console
$ systemctl show -p MemoryMax payments
MemoryMax=1073741824
```

The limit, without the heap setting next to it.

</details>

</details>

<details>
<summary><b>Decision 4 of 5</b>: open it when you have found the best move</summary>

**Heap = limit. Fix it.**

<details>
<summary><b>A.</b> <code>sudo sed -i 's/-Xmx1g/-Xmx2g/' /etc/systemd/system/payments.service</code></summary>

**Not this one.**

A bigger heap under the same 1G limit makes it worse: the heap grows into the room non-heap needs.

</details>

<details>
<summary><b>B.</b> <code>sudo systemctl set-property payments MemoryMax=2G</code></summary>

**Works, but there is a quicker move.**

Works (it writes a persistent drop-in), but 2G is a guess. Size it from the heap.

</details>

<details>
<summary><b>C.</b> sudo systemctl edit payments (MemoryMax=1400M), restart</summary>

**Best move.**

```console
$ sudo systemctl edit payments
Successfully installed edited file '/etc/systemd/system/payments.service.d/override.conf'.

$ sudo systemctl restart payments
```

Headroom: limit = heap x \~1.4 for metaspace, threads, direct buffers. A drop-in, so the unit stays the vendor's.

</details>

</details>

<details>
<summary><b>Decision 5 of 5</b>: open it when you have found the best move</summary>

**Prove it stays up.**

<details>
<summary><b>A.</b> <code>systemctl status payments --no-pager | head -6</code><br><code>cat /sys/fs/cgroup/system.slice/payments.service/memory.current</code></summary>

**Best move.**

```console
$ systemctl status payments --no-pager | head -6
● payments.service - Payments settlement service
     Loaded: loaded (/etc/systemd/system/payments.service; disabled; preset: enabled)
    Drop-In: /etc/systemd/system/payments.service.d
             └─override.conf
     Active: active (running) since Tue 2026-09-22 20:02:35 UTC; 1min 10s ago
 Invocation: 9b06f27677adc09449329397b2614b6a

$ cat /sys/fs/cgroup/system.slice/payments.service/memory.current
1311498240
```

Active for over a minute (it used to die within seconds); memory.current plateaus under the new limit.

</details>

<details>
<summary><b>B.</b> <code>sudo systemctl daemon-reload</code></summary>

**Not this one.**

```console
$ sudo systemctl daemon-reload
(no output)
```

systemctl edit already reloaded. Nothing to prove with it.

</details>

<details>
<summary><b>C.</b> <code>systemctl is-active payments</code></summary>

**Works, but there is a quicker move.**

```console
$ systemctl is-active payments
active
```

Active now - says nothing about the next minute.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** -Xmx1g with MemoryMax=1G: heap plus non-heap (metaspace, threads, buffers) exceeded the cgroup limit, so the cgroup OOM killer ended the JVM (137).

**The fix.** Give the cgroup headroom (MemoryMax \~1.4x heap) or size the heap as a percentage (-XX:MaxRAMPercentage=75).

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/payments-restarts-every-few-minutes-with-137/?utm_source=github&utm_campaign=repo)
