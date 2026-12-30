# Inventory will not come up after the deploy

Linux · 4 decisions · about 3 min

> **P2** · pager
>
> **inventory has not served a request since the deploy**
>
> The pipeline says "service started". It should listen on port 8081. Fix it without changing the unit or the port.

Decision 1 of 4. Choose, then open your choice.

**The deploy says it started. What do you check first?**

<details>
<summary><b>A.</b> <code>systemctl status inventory --no-pager</code><br><code>journalctl -u inventory --no-pager -n 30</code></summary>

**Best move.**

```console
$ systemctl status inventory --no-pager
...
     Active: active (running) since Tue 2026-09-22 20:00:04 UTC; 100ms ago
...
   Main PID: 17388 (java)
...

$ journalctl -u inventory --no-pager -n 30
...
Sep 22 19:59:50 oncall-lab systemd[1]: inventory.service: Main process exited, code=exited, status=1/FAILURE
...
Sep 22 19:59:55 oncall-lab systemd[1]: inventory.service: Scheduled restart job, restart counter is at 478.
...
Sep 22 19:59:57 oncall-lab java[16935]: Web server failed to start. Port 8081 was already in use.
...
Sep 22 19:59:58 oncall-lab systemd[1]: inventory.service: Main process exited, code=exited, status=1/FAILURE
...
```

status says active (running), but only for a moment. The journal says why: Port 8081 was already in use. It starts, cannot bind, exits, and systemd restarts it.

</details>

<details>
<summary><b>B.</b> <code>sudo systemctl restart inventory</code></summary>

**Not this one.**

```console
$ sudo systemctl restart inventory
(no output)
```

systemd already restarts it every few seconds; one more attempt hits the same busy port.

</details>

<details>
<summary><b>C.</b> <code>journalctl -u inventory -n 30 --no-pager</code></summary>

**Works, but there is a quicker move.**

```console
$ journalctl -u inventory -n 30 --no-pager
Sep 22 19:59:50 oncall-lab java[16928]: Web server failed to start. Port 8081 was already in use.
...
Sep 22 19:59:50 oncall-lab java[16928]: Identify and stop the process that's listening on port 8081 or configure this application to listen on anothe…
...
Sep 22 19:59:55 oncall-lab systemd[1]: inventory.service: Scheduled restart job, restart counter is at 478.
...
Sep 22 19:59:57 oncall-lab java[16935]: Web server failed to start. Port 8081 was already in use.
...
Sep 22 19:59:57 oncall-lab java[16935]: Identify and stop the process that's listening on port 8081 or configure this application to listen on anothe…
...
```

The whole Spring error and the restart counter (over 470), but not that the unit claims to be running right now.

</details>

<details>
<summary><b>Decision 2 of 4</b>: open it when you have found the best move</summary>

**"Port 8081 was already in use". Who holds it?**

<details>
<summary><b>A.</b> <code>sudo ss -tlnp | grep 8081</code></summary>

**Best move.**

```console
$ sudo ss -tlnp | grep 8081
LISTEN 0      100          0.0.0.0:8081      0.0.0.0:*   users:(("java",pid=17385,fd=4))
```

As root, ss shows the owner: a java process, pid 17385.

</details>

<details>
<summary><b>B.</b> <code>ss -tlnp | grep 8081</code></summary>

**Not this one.**

```console
$ ss -tlnp | grep 8081
LISTEN 0      100          0.0.0.0:8081      0.0.0.0:*
```

Without sudo, ss hides the process of other users: you see LISTEN on 8081 but not who.

</details>

<details>
<summary><b>C.</b> <code>sudo lsof -i :8081</code></summary>

**Works, but there is a quicker move.**

```console
$ sudo lsof -i :8081
COMMAND   PID USER    FD TYPE DEVICE SIZE/OFF NODE NAME
java    17385 appuser 4u IPv4 34243       0t0  TCP *:8081 (LISTEN)
```

Same answer in lsof's format.

</details>

</details>

<details>
<summary><b>Decision 3 of 4</b>: open it when you have found the best move</summary>

**A java process holds 8081. Is it the service itself?**

<details>
<summary><b>A.</b> <code>systemctl show -p MainPID --value inventory</code><br><code>systemctl status $(sudo lsof -t -i :8081) --no-pager</code><br><code>ps -o pid,ppid,user,etime,args -p $(sudo lsof -t -i :8081)</code></summary>

**Best move.**

```console
$ systemctl show -p MainPID --value inventory
17388

$ systemctl status $(sudo lsof -t -i :8081) --no-pager
● session-7.scope - Session 7 of User appuser
     Loaded: loaded (/run/systemd/transient/session-7.scope; transient)
  Transient: yes
     Active: active (abandoned) since Sat 2026-09-19 16:00:03 UTC; 3d 4h ago
      Tasks: 1
     CGroup: /user.slice/user-1001.slice/session-7.scope
             └─17385 java -jar /opt/app/inventory.jar --spring.profiles.active=local

$ ps -o pid,ppid,user,etime,args -p $(sudo lsof -t -i :8081)
    PID    PPID USER         ELAPSED COMMAND
  17385       1 appuser   3-04:00:02 java -jar /opt/app/inventory.jar --spring.profiles.active=local
```

MainPID is a different PID; the listener belongs to an abandoned session scope of appuser, up for 3 days with a local profile: a forgotten test run.

</details>

<details>
<summary><b>B.</b> <code>ps -fp $(sudo lsof -t -i :8081)</code></summary>

**Works, but there is a quicker move.**

```console
$ ps -fp $(sudo lsof -t -i :8081)
UID          PID    PPID  C STIME TTY          TIME CMD
appuser    17385       1  0 Sep19 ?        00:18:14 java -jar /opt/app/inventory.jar --spring.profiles.active=local
```

Shows the command line, not which unit or session owns it.

</details>

<details>
<summary><b>C.</b> <code>sudo kill -9 17385</code></summary>

**Not this one.**

Before you know what it is - and -9 on a Java program that shuts down cleanly on TERM.

</details>

</details>

<details>
<summary><b>Decision 4 of 4</b>: open it when you have found the best move</summary>

**A leftover hand-started copy. Fix it without changing the unit or the port.**

<details>
<summary><b>A.</b> <code>sudo kill -9 $(sudo lsof -t -i :8081)</code></summary>

**Not this one.**

It would work, but SIGTERM lets the Java program shut down cleanly. Escalate only if it refuses.

</details>

<details>
<summary><b>B.</b> <code>sudo kill $(sudo lsof -t -i :8081)</code><br><code>systemctl status inventory --no-pager</code><br><code>sudo ss -tlnp | grep 8081</code></summary>

**Best move.**

```console
$ sudo kill $(sudo lsof -t -i :8081)

$ systemctl status inventory --no-pager
● inventory.service - Inventory API
     Loaded: loaded (/etc/systemd/system/inventory.service; disabled; preset: enabled)
     Active: active (running) since Tue 2026-09-22 20:00:12 UTC; 5s ago
 Invocation: 1aab8e100f058d00b245e4a2f37ea591
   Main PID: 17399 (java)
      Tasks: 41 (limit: 4583)
     Memory: 209.0M (peak: 209.0M)
        CPU: 45ms
     CGroup: /system.slice/inventory.service
             └─17399 /usr/bin/java -jar /opt/app/inventory.jar
...
Sep 22 20:00:14 oncall-lab java[17399]: 2026-09-22T20:00:14.600+00:00  INFO 17399 --- [inventory] [           main] o.s…
Sep 22 20:00:14 oncall-lab java[17399]: 2026-09-22T20:00:14.600+00:00  INFO 17399 --- [inventory] [           main] o.s…
Sep 22 20:00:14 oncall-lab java[17399]: 2026-09-22T20:00:14.600+00:00  INFO 17399 --- [inventory] [           main] c.p…

$ sudo ss -tlnp | grep 8081
LISTEN 0      100          0.0.0.0:8081      0.0.0.0:*   users:(("java",pid=17399,fd=4))
```

SIGTERM the stray; the unit keeps trying by itself, and its next try binds 8081: the listener is now its own MainPID.

</details>

<details>
<summary><b>C.</b> <code>sudo sed -i 's/8081/8082/' /etc/systemd/system/inventory.service</code></summary>

**Not this one.**

Moves the service instead of removing the squatter - and the brief says the port stays.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** A hand-started copy of inventory.jar (nohup, abandoned session, 3 days old) held port 8081, so every start of the unit failed with "Port already in use".

**The fix.** SIGTERM the stray process; the unit's next try binds 8081.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/inventory-will-not-come-up-after-the-deploy/?utm_source=github&utm_campaign=repo)
