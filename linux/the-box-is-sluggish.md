# The box is sluggish

Linux · 5 decisions · about 4 min

> **P2** · pager
>
> **oncall-lab sluggish, orders latency up**
>
> Everything feels slow; SSH takes a moment to echo. Find what is eating the CPU and stop it - politely first.

Decision 1 of 5. Choose, then open your choice.

**Everything is slow. Find the CPU eater.**

<details>
<summary><b>A.</b> <code>free -h</code></summary>

**Not this one.**

```console
$ free -h
               total        used        free      shared  buff/cache   available
Mem:           5.8Gi       1.4Gi       2.0Gi       4.1Mi       2.8Gi       4.4Gi
Swap:          4.0Gi        12Mi       4.0Gi
```

Memory is fine; the symptom is CPU.

</details>

<details>
<summary><b>B.</b> <code>ps -eo pid,user,pcpu,stat,comm --sort=-pcpu | head -4</code></summary>

**Best move.**

```console
$ ps -eo pid,user,pcpu,stat,comm --sort=-pcpu | head -4
    PID USER     %CPU STAT COMMAND
  17385 appuser  99.4 R    cpu-burner
   1210 appuser   1.3 S    java
      1 root      0.0 Ss   systemd
```

`ps --sort=-pcpu` ranks by CPU: cpu-burner at \~99%.

</details>

<details>
<summary><b>C.</b> <code>top -b -n 1 | head -9</code></summary>

**Works, but there is a quicker move.**

```console
$ top -b -n 1 | head -9
top - 20:00:04 up 2:17,  1 user,  load average: 2.28, 1.71, 0.95
Tasks:  46 total,   2 running,  44 sleeping,   0 stopped,   0 zombie
%Cpu(s): 50.4 us,  1.1 sy,  0.0 ni, 48.5 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   5925.1 total,   2074.0 free,   1386.9 used,   2865.2 buff/cache
MiB Swap:   4096.0 total,   4083.7 free,     12.3 used.   4538.1 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  17385 appuser   20   0   61200  24800   7440 R  99.4   0.4  67:37.01 cpu-burner
   1210 appuser   20   0 3404344 610964 183288 S   1.3  10.1   1:46.89 java
```

Same answer, more to read. Fine as a first look.

</details>

<details>
<summary><b>D.</b> <code>sudo systemctl restart orders</code></summary>

**Not this one.**

orders is the victim, not the cause. Restarting it drops its requests and the box stays slow.

</details>

<details>
<summary><b>Decision 2 of 5</b>: open it when you have found the best move</summary>

**cpu-burner, user appuser, 99%. Who started it?**

<details>
<summary><b>A.</b> <code>systemctl status cpu-burner</code></summary>

**Not this one.**

```console
$ systemctl status cpu-burner
Unit cpu-burner.service could not be found.
```

It is not a unit, so there is no cpu-burner.service. Ask systemd by PID instead: systemctl status \<PID>.

</details>

<details>
<summary><b>B.</b> <code>pstree -p | grep cpu-burner</code></summary>

**Works, but there is a quicker move.**

```console
$ pstree -p | grep cpu-burner
           └─cpu-burner(17385)
```

Shows it hangs off systemd (PID 1), but not which session or unit owns it.

</details>

<details>
<summary><b>C.</b> <code>ps -p $(pgrep -o cpu-burner) -o pid,ppid,user,stat,args</code><br><code>systemctl status $(pgrep -o cpu-burner) --no-pager | head -5</code></summary>

**Best move.**

```console
$ ps -p $(pgrep -o cpu-burner) -o pid,ppid,user,stat,args
    PID    PPID USER     STAT COMMAND
  17385       1 appuser  R    /opt/app/bin/cpu-burner --threads 2 --profile aggressive

$ systemctl status $(pgrep -o cpu-burner) --no-pager | head -5
● session-4.scope - Session 4 of User appuser
     Loaded: loaded (/run/systemd/transient/session-4.scope; transient)
  Transient: yes
     Active: active (abandoned) since Tue 2026-09-22 18:52:03 UTC; 1h 8min ago
      Tasks: 1
```

PPID 1 (orphaned) and its unit is an abandoned session scope: someone ran it by hand and logged out. Not a service.

</details>

</details>

<details>
<summary><b>Decision 3 of 5</b>: open it when you have found the best move</summary>

**An orphan from someone's session. Stop it - politely first.**

<details>
<summary><b>A.</b> <code>sudo kill -9 $(pgrep -o cpu-burner)</code></summary>

**Not this one.**

Skips the polite step. TERM first gives a program the chance to clean up; KILL only when it refuses.

</details>

<details>
<summary><b>B.</b> <code>sudo kill $(pgrep -o cpu-burner)</code><br><code>ps -p $(pgrep -o cpu-burner) -o pid,stat,comm</code></summary>

**Best move.**

```console
$ sudo kill $(pgrep -o cpu-burner)

$ ps -p $(pgrep -o cpu-burner) -o pid,stat,comm
    PID STAT COMMAND
  17385 R    cpu-burner
```

Plain kill = SIGTERM, the polite request. Then check: still R - it ignores TERM.

</details>

<details>
<summary><b>C.</b> <code>sudo systemctl stop session-4.scope</code></summary>

**Not this one.**

It would end it (TERM, then KILL after a timeout) - and everything else in that session. Target the process.

</details>

</details>

<details>
<summary><b>Decision 4 of 5</b>: open it when you have found the best move</summary>

**It ignored SIGTERM. Now what?**

<details>
<summary><b>A.</b> <code>sudo kill -STOP $(pgrep -o cpu-burner)</code></summary>

**Not this one.**

STOP pauses it - the CPU comes back, but the process is still there for someone to resume.

</details>

<details>
<summary><b>B.</b> <code>sudo kill -9 $(pgrep -o cpu-burner)</code><br><code>pgrep -a cpu-burner; echo "burners left: $(pgrep cpu-burner | wc -l)"</code></summary>

**Best move.**

```console
$ sudo kill -9 $(pgrep -o cpu-burner)

$ pgrep -a cpu-burner; echo "burners left: $(pgrep cpu-burner | wc -l)"
burners left: 0
```

SIGKILL cannot be caught or ignored. Gone.

</details>

<details>
<summary><b>C.</b> <code>sudo kill -HUP $(pgrep -o cpu-burner)</code></summary>

**Not this one.**

HUP means "hang up / reload". It is not a stronger TERM; KILL is the one a process cannot ignore.

</details>

</details>

<details>
<summary><b>Decision 5 of 5</b>: open it when you have found the best move</summary>

**Confirm the box recovers.**

<details>
<summary><b>A.</b> <code>ps -eo pid,user,pcpu,stat,comm --sort=-pcpu | head -4</code></summary>

**Best move.**

```console
$ ps -eo pid,user,pcpu,stat,comm --sort=-pcpu | head -4
    PID USER     %CPU STAT COMMAND
   1210 appuser   1.3 S    java
      1 root      0.0 Ss   systemd
      2 root      0.0 S    kthreadd
```

cpu-burner is gone and nothing else takes its place. The load average follows over the next minutes: it is an average over 1, 5 and 15 minutes.

</details>

<details>
<summary><b>B.</b> <code>top -b -n 1 | head -3</code></summary>

**Works, but there is a quicker move.**

```console
$ top -b -n 1 | head -3
top - 20:00:05 up 2:17,  1 user,  load average: 2.27, 1.71, 0.94
Tasks:  45 total,   1 running,  44 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.7 us,  0.3 sy,  0.0 ni, 99.0 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
```

The CPU is idle again at once. The load average still shows the last minutes and falls slowly. The process list says more: the hog is gone.

</details>

<details>
<summary><b>C.</b> <code>sudo reboot</code></summary>

**Not this one.**

The box is already recovering. A reboot drops everyone for nothing.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** An orphaned cpu-burner started by hand under appuser (PPID 1, abandoned session scope) used \~99% CPU and ignored SIGTERM.

**The fix.** kill (TERM) first, check, then kill -9; tell the owner. Not a service, so nothing restarts it.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/the-box-is-sluggish/?utm_source=github&utm_campaign=repo)
