# The OOM killer shot the wrong process

Linux · 5 decisions · about 4 min

> **P2** · pager, 19:25
>
> **orders dropped every request and restarted (oom-kill)**
>
> It came back on its own. The last on-call closed it: "JVM ran out of memory, restarted, fine now". It is not fine.

Decision 1 of 5. Choose, then open your choice.

**systemd says the OOM killer took orders. Check what really happened.**

<details>
<summary><b>A.</b> <code>journalctl -u orders -n 20 --no-pager</code></summary>

**Not this one.**

```console
$ journalctl -u orders -n 20 --no-pager
Sep 22 17:43:01 oncall-lab java[1210]: 2026-09-22T17:43:01.674Z  INFO 1210 --- [orders] [           main] lab.orders.OrdersApplication             : …
Sep 22 17:43:01 oncall-lab java[1210]: 2026-09-22T17:43:01.674Z  INFO 1210 --- [orders] [           main] lab.orders.OrdersApplication             : …
Sep 22 17:43:01 oncall-lab systemd[1]: Started orders.service - Orders API (Spring Boot).
Sep 22 17:43:01 oncall-lab java[1210]: 2026-09-22T17:43:01.674Z  INFO 1210 --- [orders] [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : …
Sep 22 17:43:01 oncall-lab java[1210]: 2026-09-22T17:43:01.674Z  INFO 1210 --- [orders] [           main] com.zaxxer.hikari.HikariDataSource       : …
Sep 22 17:43:01 oncall-lab java[1210]: 2026-09-22T17:43:01.674Z  INFO 1210 --- [orders] [           main] com.zaxxer.hikari.pool.HikariPool        : …
Sep 22 17:43:01 oncall-lab java[1210]: 2026-09-22T17:43:01.674Z  INFO 1210 --- [orders] [           main] com.zaxxer.hikari.HikariDataSource       : …
Sep 22 17:43:01 oncall-lab java[1210]: 2026-09-22T17:43:01.674Z  INFO 1210 --- [orders] [           main] o.s.b.a.e.web.EndpointLinksResolver      : …
Sep 22 17:43:01 oncall-lab java[1210]: 2026-09-22T17:43:01.697Z  INFO 1210 --- [orders] [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : …
Sep 22 17:43:01 oncall-lab java[1210]: Started OrdersApplication in 7.412 seconds (process running for 8.1)
...
Sep 22 19:22:03 oncall-lab systemd[1]: orders.service: Failed with result 'oom-kill'.
Sep 22 19:22:08 oncall-lab systemd[1]: orders.service: Scheduled restart job, restart counter is at 1.
Sep 22 19:22:08 oncall-lab systemd[1]: Started orders.service - Orders API (Spring Boot).
```

systemd only knows its process was OOM-killed. The kernel log says who was asking for memory.

</details>

<details>
<summary><b>B.</b> <code>sudo dmesg -T | grep -i "killed process"</code></summary>

**Works, but there is a quicker move.**

```console
$ sudo dmesg -T | grep -i "killed process"
[Tue Sep 22 18:23:00 2026] Out of memory: Killed process 2211 (python3) total-vm:5410244kB, anon-rss:5102336kB, file-rss:1280kB, shmem-rss:0kB, UID:1…
[Tue Sep 22 19:22:03 2026] Out of memory: Killed process 1210 (java) total-vm:4200000kB, anon-rss:1468400kB, file-rss:159360kB, shmem-rss:12240kB, UI…
```

Shows who was killed, not who triggered it.

</details>

<details>
<summary><b>C.</b> <code>journalctl -k --no-pager -g "oom|Killed process"</code></summary>

**Best move.**

```console
$ journalctl -k --no-pager -g "oom|Killed process"
Sep 22 18:23:00 oncall-lab kernel: python3 invoked oom-killer: gfp_mask=0x140dca(GFP_HIGHUSER_MOVABLE|__GFP_COMP|__GFP_ZERO), order=0, oom_score_adj=0
Sep 22 18:23:00 oncall-lab kernel: oom-kill:constraint=CONSTRAINT_NONE,nodemask=(null),cpuset=/,mems_allowed=0,global_oom,task_memcg=/user.slice/user…
Sep 22 18:23:00 oncall-lab kernel: Out of memory: Killed process 2211 (python3) total-vm:5410244kB, anon-rss:5102336kB, file-rss:1280kB, shmem-rss:0k…
Sep 22 19:22:03 oncall-lab kernel: python3 invoked oom-killer: gfp_mask=0x140cca(GFP_HIGHUSER_MOVABLE|__GFP_COMP), order=0, oom_score_adj=-200
Sep 22 19:22:03 oncall-lab kernel: [  pid  ]   uid  tgid total_vm      rss rss_anon rss_file rss_shmem pgtables_bytes swapents oom_score_adj name
Sep 22 19:22:03 oncall-lab kernel: oom-kill:constraint=CONSTRAINT_NONE,nodemask=(null),cpuset=/,mems_allowed=0,global_oom,task_memcg=/system.slice/or…
Sep 22 19:22:03 oncall-lab kernel: Out of memory: Killed process 1210 (java) total-vm:4200000kB, anon-rss:1468400kB, file-rss:159360kB, shmem-rss:122…
Sep 22 19:22:03 oncall-lab kernel: oom_reaper: reaped process 1210 (java), now anon-rss:0kB, file-rss:0kB, shmem-rss:0kB
```

The kernel's report: "python3 invoked oom-killer" - and then killed java. The JVM was the victim, not the cause.

</details>

<details>
<summary><b>Decision 2 of 5</b>: open it when you have found the best move</summary>

**python3 triggered it, java paid. Is it still around?**

<details>
<summary><b>A.</b> <code>journalctl -k --no-pager | grep -A4 "Tasks state"</code><br><code>ps -eo pid,user,rss,etime,cmd --sort=-rss | head -4</code></summary>

**Best move.**

```console
$ journalctl -k --no-pager | grep -A4 "Tasks state"
Sep 22 19:22:03 oncall-lab kernel: Tasks state (memory values in pages):
Sep 22 19:22:03 oncall-lab kernel: [  pid  ]   uid  tgid total_vm      rss rss_anon rss_file rss_shmem pgtables_bytes swapents oom_score_adj name
Sep 22 19:22:03 oncall-lab kernel: [    700]     0   700     3940     2210      540     1670         0    61440        0         -1000 sshd
Sep 22 19:22:03 oncall-lab kernel: [   1210]  1001  1210  1050000   410000   367100    39840      3060  3276800   320000             0 java
Sep 22 19:22:03 oncall-lab kernel: [  17385]  1001 17385   722000   389000   387700     1300         0  3190784   330000          -200 python3

$ ps -eo pid,user,rss,etime,cmd --sort=-rss | head -4
    PID USER         RSS     ELAPSED CMD
  17385 appuser  2890000       49:02 /usr/bin/python3 /opt/app/reports/build_report.py --month prev
  17386 appuser   610964       37:56 /usr/bin/java -Xmx512m -jar /opt/app/orders.jar
    415 root       27100    02:17:02 /sbin/multipathd -d -s
```

The OOM table shows python3 as big as java; ps shows the report job still running, at 2.9 GB by now.

</details>

<details>
<summary><b>B.</b> <code>sudo systemctl restart orders</code></summary>

**Not this one.**

orders is fine for now. The leak is still growing and will trigger the next kill.

</details>

<details>
<summary><b>C.</b> <code>ps aux --sort=-rss | head -4</code></summary>

**Works, but there is a quicker move.**

```console
$ ps aux --sort=-rss | head -4
USER         PID %CPU %MEM     VSZ     RSS TTY      STAT START   TIME COMMAND
appuser    17385 88.1 47.6 3410000 2890000 ?        R    19:11  43:11 /usr/bin/python3 /opt/app/reports/build_report.py --month prev
appuser    17386  1.3 10.1 3404344  610964 ?        S    19:22   0:29 /usr/bin/java -Xmx512m -jar /opt/app/orders.jar
root         415  0.0  0.4   81300   27100 ?        SLsl 17:43   0:01 /sbin/multipathd -d -s
```

Same ranking, more columns to scan.

</details>

</details>

<details>
<summary><b>Decision 3 of 5</b>: open it when you have found the best move</summary>

**Why did the kernel prefer java over the bigger leaker?**

<details>
<summary><b>A.</b> <code>cat /proc/$(pgrep -f build_report)/oom_score</code></summary>

**Works, but there is a quicker move.**

```console
$ cat /proc/$(pgrep -f build_report)/oom_score
722
```

The final score, with the adjustment already inside: you cannot see that someone skewed it.

</details>

<details>
<summary><b>B.</b> <code>sudo kill -9 $(pgrep java)</code></summary>

**Not this one.**

Kills the API by hand - what the OOM killer did, minus the excuse.

</details>

<details>
<summary><b>C.</b> <code>cat /proc/$(pgrep -f build_report)/oom_score_adj</code></summary>

**Best move.**

```console
$ cat /proc/$(pgrep -f build_report)/oom_score_adj
-200
```

oom_score_adj -200 on the job: someone protected the batch job at the JVM's expense.

</details>

</details>

<details>
<summary><b>Decision 4 of 5</b>: open it when you have found the best move</summary>

**Stop the next OOM, and make the right process pay next time.**

<details>
<summary><b>A.</b> <code>echo -1000 | sudo tee /proc/$(systemctl show -p MainPID --value orders)/oom_score_adj</code></summary>

**Not this one.**

-1000 = never killable. When the box runs out, the kernel has to kill something - often something worse.

</details>

<details>
<summary><b>B.</b> <code>echo -500 | sudo tee /proc/$(systemctl show -p MainPID --value orders)/oom_score_adj</code></summary>

**Works, but there is a quicker move.**

Works for this process only: the next restart loses it. Put it in the unit.

</details>

<details>
<summary><b>C.</b> kill the job; OOMScoreAdjust=-500 for orders in a drop-in; restart; check</summary>

**Best move.**

```console
$ sudo kill $(pgrep -f build_report)

$ sudo systemctl edit orders
Successfully installed edited file '/etc/systemd/system/orders.service.d/override.conf'.

$ sudo systemctl restart orders

$ cat /proc/$(systemctl show -p MainPID --value orders)/oom_score_adj
-500
```

Stop the runaway job now; a negative OOMScoreAdjust in the unit (not -1000) survives restarts.

</details>

</details>

<details>
<summary><b>Decision 5 of 5</b>: open it when you have found the best move</summary>

**And the report job itself, which ran from cron?**

<details>
<summary><b>A.</b> report-builder.service (MemoryMax=1500M) + .timer at 02:30; enable the timer; remove the cron line</summary>

**Best move.**

```console
$ sudo tee /etc/systemd/system/report-builder.service <<'EOF' ...
[Unit]
Description=Monthly order report

[Service]
Type=oneshot
User=appuser
ExecStart=/usr/bin/python3 /opt/app/reports/build_report.py --month prev
MemoryMax=1500M

$ sudo tee /etc/systemd/system/report-builder.timer <<'EOF' ...
[Unit]
Description=Run the monthly order report

[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true

[Install]
WantedBy=timers.target

$ sudo systemctl daemon-reload

$ sudo systemctl enable --now report-builder.timer
Created symlink '/etc/systemd/system/timers.target.wants/report-builder.timer' → '/etc/systemd/system/report-builder.timer'.

$ sudo rm /etc/cron.d/report-builder
```

Its own cgroup with a limit: the job can only OOM itself. Enable the TIMER; drop the cron entry so it does not run twice.

</details>

<details>
<summary><b>B.</b> <code>sudo systemctl enable --now report-builder.service</code></summary>

**Not this one.**

Enable the timer, not the oneshot service: that runs the job now (and at boot) instead of on schedule.

</details>

<details>
<summary><b>C.</b> <code>sudo sed -i 's|appuser *|root systemd-run --scope --uid=appuser -p MemoryMax=1500M |' /etc/cron.d/report-builder</code></summary>

**Works, but there is a quicker move.**

Gives it a cgroup limit from cron - works, but a timer gives you a journal, status and a schedule you can list.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** A cron-run python3 build_report.py leaked memory and had oom_score_adj -200, so the host OOM killer chose the orders JVM.

**The fix.** Kill the job, OOMScoreAdjust=-500 on orders, run the job as a service with MemoryMax from a timer.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/the-oom-killer-shot-the-wrong-process/?utm_source=github&utm_campaign=repo)
