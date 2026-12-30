# report.service will not start

Linux · 5 decisions · about 4 min

> **ticket**
>
> **report.service has never started**
>
> Someone added a nightly report service before they left. It has not run once. Get it running without rewriting the unit.

Decision 1 of 5. Choose, then open your choice.

**A service that never starts. What do you run first?**

<details>
<summary><b>A.</b> <code>systemctl status report --no-pager</code></summary>

**Best move.**

```console
$ systemctl status report --no-pager
× report.service - Nightly report generator
     Loaded: loaded (/etc/systemd/system/report.service; disabled; preset: enabled)
     Active: failed (Result: exit-code) since Tue 2026-09-22 20:00:04 UTC; 100ms ago
 Invocation: 6af93d44964d212097400c72201ee879
    Process: 17387 ExecStart=/home/learner/oncall-lab/labs/1a-linux/systemd/report/generate-report.sh (code=exited, sta…
   Main PID: 17387 (code=exited, status=203/EXEC)
        CPU: 8ms

Sep 22 20:00:03 oncall-lab systemd[1]: report.service: Unable to locate executable '/home/learner/oncall-lab/labs/1a-li…
Sep 22 20:00:03 oncall-lab systemd[1]: report.service: Failed at step EXEC spawning /home/learner/oncall-lab/labs/1a-li…
...
Sep 22 20:00:04 oncall-lab systemd[1]: report.service: Failed at step EXEC spawning /home/learner/oncall-lab/labs/1a-li…
Sep 22 20:00:04 oncall-lab systemd[1]: report.service: Main process exited, code=exited, status=203/EXEC
Sep 22 20:00:04 oncall-lab systemd[1]: report.service: Failed with result 'exit-code'.
```

`systemctl status` gives the state, the exit status and the last log lines in one screen. Read before you touch.

</details>

<details>
<summary><b>B.</b> <code>journalctl -u report -n 20 --no-pager</code></summary>

**Works, but there is a quicker move.**

```console
$ journalctl -u report -n 20 --no-pager
Sep 22 20:00:03 oncall-lab systemd[1]: report.service: Unable to locate executable '/home/learner/oncall-lab/labs/1a-linux/systemd/report/generate-re…
Sep 22 20:00:03 oncall-lab systemd[1]: report.service: Failed at step EXEC spawning /home/learner/oncall-lab/labs/1a-linux/systemd/report/generate-re…
Sep 22 20:00:03 oncall-lab systemd[1]: report.service: Main process exited, code=exited, status=203/EXEC
Sep 22 20:00:03 oncall-lab systemd[1]: report.service: Failed with result 'exit-code'.
```

The log has the error too, but without the state and the exit code (203/EXEC) that tell you which kind of failure this is.

</details>

<details>
<summary><b>C.</b> <code>sudo rm /etc/systemd/system/report.service</code></summary>

**Not this one.**

Deleting and rewriting the unit throws away the evidence. Read what systemd tells you first.

</details>

<details>
<summary><b>D.</b> <code>sudo systemctl restart report</code></summary>

**Not this one.**

```console
$ sudo systemctl restart report
(no output)
```

Restarting a unit you have not read just fails again the same way - and adds noise to the log you are about to read.

</details>

<details>
<summary><b>Decision 2 of 5</b>: open it when you have found the best move</summary>

**`status=203/EXEC`, "Unable to locate executable '.../generate-report.sh'". What next?**

<details>
<summary><b>A.</b> <code>ls -l /home/learner/oncall-lab/labs/1a-linux/systemd/report/</code></summary>

**Best move.**

```console
$ ls -l /home/learner/oncall-lab/labs/1a-linux/systemd/report/
total 4
-rw-r--r-- 1 learner learner 122 Sep 22 20:00 report.sh
```

203/EXEC means systemd could not exec the program. Compare the path it wanted with what is really on disk.

</details>

<details>
<summary><b>B.</b> <code>sudo chmod +x /home/learner/oncall-lab/labs/1a-linux/systemd/report/generate-report.sh</code></summary>

**Not this one.**

```console
$ sudo chmod +x /home/learner/oncall-lab/labs/1a-linux/systemd/report/generate-report.sh
chmod: cannot access '/home/learner/oncall-lab/labs/1a-linux/systemd/report/generate-report.sh': No such file or directory
```

You cannot fix the permissions of a file that does not exist. Look first.

</details>

<details>
<summary><b>C.</b> <code>systemd-analyze verify /etc/systemd/system/report.service</code></summary>

**Works, but there is a quicker move.**

```console
$ systemd-analyze verify /etc/systemd/system/report.service
report.service: Command /home/learner/oncall-lab/labs/1a-linux/systemd/report/generate-report.sh is not executable: No such file or directory
```

verify catches a missing executable before you start a unit - useful, but `ls -l` shows the real file name and its mode in one go.

</details>

</details>

<details>
<summary><b>Decision 3 of 5</b>: open it when you have found the best move</summary>

**The unit wants `generate-report.sh`, the directory has `report.sh` (and no x bit). Fix the first problem the box told you about.**

<details>
<summary><b>A.</b> <code>sudo nano /usr/lib/systemd/system/report.service</code></summary>

**Not this one.**

Wrong file: this unit lives in /etc/systemd/system (status says so on the Loaded: line). /usr/lib is for packages.

</details>

<details>
<summary><b>B.</b> <code>sudo sed -i 's|generate-report.sh|report.sh|' /etc/systemd/system/report.service</code><br><code>sudo systemctl daemon-reload</code><br><code>sudo systemctl start report</code></summary>

**Best move.**

```console
$ sudo sed -i 's|generate-report.sh|report.sh|' /etc/systemd/system/report.service

$ sudo systemctl daemon-reload

$ sudo systemctl start report
```

Point ExecStart at the real file, `daemon-reload` so systemd re-reads the unit, then start it.

</details>

<details>
<summary><b>C.</b> <code>sudo systemctl enable report</code></summary>

**Not this one.**

```console
$ sudo systemctl enable report
Created symlink '/etc/systemd/system/multi-user.target.wants/report.service' → '/etc/systemd/system/report.service'.
```

`enable` only creates the boot symlink. It changes nothing about which file systemd tries to run.

</details>

</details>

<details>
<summary><b>Decision 4 of 5</b>: open it when you have found the best move</summary>

**Did it work?**

<details>
<summary><b>A.</b> <code>systemctl is-active report</code></summary>

**Works, but there is a quicker move.**

```console
$ systemctl is-active report
failed
```

Tells you it is not active, but not why. status shows the new error.

</details>

<details>
<summary><b>B.</b> <code>sudo systemctl reset-failed report</code></summary>

**Not this one.**

reset-failed only clears the failed flag. It does not tell you anything and fixes nothing.

</details>

<details>
<summary><b>C.</b> <code>systemctl status report --no-pager</code><br><code>journalctl -u report -n 3 --no-pager -o cat</code></summary>

**Best move.**

```console
$ systemctl status report --no-pager
× report.service - Nightly report generator
     Loaded: loaded (/etc/systemd/system/report.service; disabled; preset: enabled)
     Active: failed (Result: exit-code) since Tue 2026-09-22 20:00:05 UTC; 200ms ago
 Invocation: 4540c9a613485429d6b06b6ea2d09071
    Process: 17394 ExecStart=/home/learner/oncall-lab/labs/1a-linux/systemd/report/report.sh (code=exited, status=203/E…
   Main PID: 17394 (code=exited, status=203/EXEC)
        CPU: 8ms
...

$ journalctl -u report -n 3 --no-pager -o cat
report.service: Failed at step EXEC spawning /home/learner/oncall-lab/labs/1a-linux/systemd/report/report.sh: Permission denied
report.service: Main process exited, code=exited, status=203/EXEC
report.service: Failed with result 'exit-code'.
```

Always check after a fix. Still 203/EXEC, and status cuts the long line. The journal has its end: now it is "Permission denied", not "No such file or directory".

</details>

</details>

<details>
<summary><b>Decision 5 of 5</b>: open it when you have found the best move</summary>

**Same 203/EXEC, a different reason: the file exists but is not executable. Fix it.**

<details>
<summary><b>A.</b> <code>chmod +x /home/learner/oncall-lab/labs/1a-linux/systemd/report/report.sh</code><br><code>sudo systemctl start report</code><br><code>systemctl status report --no-pager</code></summary>

**Best move.**

```console
$ chmod +x /home/learner/oncall-lab/labs/1a-linux/systemd/report/report.sh

$ sudo systemctl start report

$ systemctl status report --no-pager
● report.service - Nightly report generator
     Loaded: loaded (/etc/systemd/system/report.service; disabled; preset: enabled)
     Active: active (running) since Tue 2026-09-22 20:00:06 UTC; 100ms ago
 Invocation: c80eb6eebb01f1aa799665d964a0ea35
   Main PID: 17396 (report.sh)
      Tasks: 2 (limit: 4583)
     Memory: 5.1M (peak: 5.1M)
        CPU: 3ms
     CGroup: /system.slice/report.service
             ├─17396 /bin/bash /home/learner/oncall-lab/labs/1a-linux/systemd/report/report.sh
...
Sep 22 20:00:05 oncall-lab systemd[1]: report.service: Failed with result 'exit-code'.
Sep 22 20:00:06 oncall-lab systemd[1]: Started report.service - Nightly report generator.
Sep 22 20:00:06 oncall-lab report.sh[17396]: report run at 20:00:06
```

Give the script its execute bit, start again, and confirm `active (running)`.

</details>

<details>
<summary><b>B.</b> <code>sudo chmod 777 /home/learner/oncall-lab/labs/1a-linux/systemd/report/report.sh</code></summary>

**Not this one.**

It would run, but now anyone on the box can rewrite a script that a service executes. +x is all it needs.

</details>

<details>
<summary><b>C.</b> <code>bash /home/learner/oncall-lab/labs/1a-linux/systemd/report/report.sh</code></summary>

**Not this one.**

Running it by hand works because bash reads it - that hides the missing x bit instead of fixing the service.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** Two causes, one at a time: ExecStart pointed at generate-report.sh but the file is report.sh, and report.sh had no execute bit. Both show up as 203/EXEC; the journal line says which.

**The fix.** Fix the path in the unit (daemon-reload), `chmod +x` the script, start it, check status.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/report-service-will-not-start/?utm_source=github&utm_campaign=repo)
