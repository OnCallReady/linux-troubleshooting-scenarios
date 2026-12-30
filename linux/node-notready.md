# Node NotReady

Linux · 5 decisions · about 4 min

> **P1** · pager
>
> **Node oncall-lab NotReady**
>
> The machine stopped checking in. The agent that checks in is kubelet (kubelet.service). The team only knows it is not running properly.

Decision 1 of 5. Choose, then open your choice.

**kubelet is not running properly. First command?**

<details>
<summary><b>A.</b> <code>systemctl status kubelet --no-pager</code></summary>

**Best move.**

```console
$ systemctl status kubelet --no-pager
● kubelet.service - kubelet: The Kubernetes Node Agent
     Loaded: loaded (/usr/lib/systemd/system/kubelet.service; enabled; preset: enabled)
     Active: activating (auto-restart) (Result: exit-code) since Tue 2026-09-22 20:00:04 UTC; 100ms ago
 Invocation: 0b39f320a519859194b83c5552f1ec38
       Docs: https://kubernetes.io/docs/
    Process: 17387 ExecStart=/usr/bin/kubelet --config=/var/lib/kubelet/config.yaml --kubeconfig=/etc/kubernetes/kubele…
   Main PID: 17387 (code=exited, status=1/FAILURE)
        CPU: 9ms

Sep 22 20:00:03 oncall-lab kubelet[17385]: E0922 run.go:72] "command failed" err="failed to run Kubelet: running with s…
...
Sep 22 20:00:04 oncall-lab systemd[1]: Started kubelet.service - kubelet: The Kubernetes Node Agent.
Sep 22 20:00:04 oncall-lab systemd[1]: kubelet.service: Main process exited, code=exited, status=1/FAILURE
Sep 22 20:00:04 oncall-lab systemd[1]: kubelet.service: Failed with result 'exit-code'.
```

status: activating (auto-restart) - it starts, dies, and systemd restarts it forever. The last log lines are cut, but they point at swap.

</details>

<details>
<summary><b>B.</b> <code>sudo reboot</code></summary>

**Not this one.**

Rebooting a node you have not diagnosed: it comes back with the same problem, minus your SSH session.

</details>

<details>
<summary><b>C.</b> <code>sudo systemctl restart kubelet</code></summary>

**Not this one.**

```console
$ sudo systemctl restart kubelet
(no output)
```

It is already being restarted every 10 seconds. One more restart changes nothing.

</details>

<details>
<summary><b>D.</b> <code>journalctl -u kubelet -n 20 --no-pager</code></summary>

**Works, but there is a quicker move.**

```console
$ journalctl -u kubelet -n 20 --no-pager
Sep 22 19:59:27 oncall-lab kubelet[1924]: I0922 kubelet.go:417] "Kubelet version" kubeletVersion="v1.37.1"
Sep 22 19:59:27 oncall-lab kubelet[1924]: E0922 run.go:72] "command failed" err="failed to run Kubelet: running with swap on is not supported, please…
Sep 22 19:59:27 oncall-lab systemd[1]: kubelet.service: Main process exited, code=exited, status=1/FAILURE
Sep 22 19:59:27 oncall-lab systemd[1]: kubelet.service: Failed with result 'exit-code'.
Sep 22 19:59:37 oncall-lab systemd[1]: kubelet.service: Scheduled restart job, restart counter is at 776.
Sep 22 19:59:37 oncall-lab kubelet[1925]: I0922 kubelet.go:417] "Kubelet version" kubeletVersion="v1.37.1"
Sep 22 19:59:37 oncall-lab kubelet[1925]: E0922 run.go:72] "command failed" err="failed to run Kubelet: running with swap on is not supported, please…
Sep 22 19:59:37 oncall-lab systemd[1]: kubelet.service: Main process exited, code=exited, status=1/FAILURE
Sep 22 19:59:37 oncall-lab systemd[1]: kubelet.service: Failed with result 'exit-code'.
Sep 22 19:59:48 oncall-lab systemd[1]: kubelet.service: Scheduled restart job, restart counter is at 777.
...
Sep 22 20:00:03 oncall-lab systemd[1]: Started kubelet.service - kubelet: The Kubernetes Node Agent.
Sep 22 20:00:03 oncall-lab systemd[1]: kubelet.service: Main process exited, code=exited, status=1/FAILURE
Sep 22 20:00:03 oncall-lab systemd[1]: kubelet.service: Failed with result 'exit-code'.
```

The full error lines, but not the state. Two commands either way.

</details>

<details>
<summary><b>Decision 2 of 5</b>: open it when you have found the best move</summary>

**The error line is cut off: "failed to run Kubelet: running with swa…". Next?**

<details>
<summary><b>A.</b> <code>journalctl -u kubelet -n 20 --no-pager | grep -i swap</code></summary>

**Works, but there is a quicker move.**

```console
$ journalctl -u kubelet -n 20 --no-pager | grep -i swap
Sep 22 19:59:37 oncall-lab kubelet[1925]: E0922 run.go:72] "command failed" err="failed to run Kubelet: running with swap on is not supported, please…
Sep 22 19:59:48 oncall-lab kubelet[1926]: E0922 run.go:72] "command failed" err="failed to run Kubelet: running with swap on is not supported, please…
Sep 22 20:00:03 oncall-lab kubelet[17385]: E0922 run.go:72] "command failed" err="failed to run Kubelet: running with swap on is not supported, pleas…
Sep 22 20:00:04 oncall-lab kubelet[17387]: E0922 run.go:72] "command failed" err="failed to run Kubelet: running with swap on is not supported, pleas…
```

Straight to the swap line - fine once you suspect it; read the whole tail first when you do not.

</details>

<details>
<summary><b>B.</b> <code>systemctl list-units --failed</code></summary>

**Not this one.**

```console
$ systemctl list-units --failed
0 loaded units listed. Pass --all to see loaded but inactive units, too.
To show all installed unit files use 'systemctl list-unit-files'.
```

kubelet is not "failed" - it is activating (auto-restart), so it is not in this list.

</details>

<details>
<summary><b>C.</b> <code>journalctl -u kubelet --no-pager -n 20</code></summary>

**Best move.**

```console
$ journalctl -u kubelet --no-pager -n 20
Sep 22 19:59:37 oncall-lab kubelet[1925]: E0922 run.go:72] "command failed" err="failed to run Kubelet: running with swap on is not supported, please…
Sep 22 19:59:37 oncall-lab systemd[1]: kubelet.service: Main process exited, code=exited, status=1/FAILURE
Sep 22 19:59:37 oncall-lab systemd[1]: kubelet.service: Failed with result 'exit-code'.
Sep 22 19:59:48 oncall-lab systemd[1]: kubelet.service: Scheduled restart job, restart counter is at 777.
Sep 22 19:59:48 oncall-lab kubelet[1926]: I0922 kubelet.go:417] "Kubelet version" kubeletVersion="v1.37.1"
Sep 22 19:59:48 oncall-lab kubelet[1926]: E0922 run.go:72] "command failed" err="failed to run Kubelet: running with swap on is not supported, please…
Sep 22 19:59:48 oncall-lab systemd[1]: kubelet.service: Main process exited, code=exited, status=1/FAILURE
Sep 22 19:59:48 oncall-lab systemd[1]: kubelet.service: Failed with result 'exit-code'.
Sep 22 20:00:03 oncall-lab kubelet[17385]: Flag --container-runtime-endpoint has been deprecated, This parameter should be set via the config file sp…
Sep 22 20:00:03 oncall-lab kubelet[17385]: I0922 kubelet.go:417] "Kubelet version" kubeletVersion="v1.37.1"
...
Sep 22 20:00:04 oncall-lab systemd[1]: Started kubelet.service - kubelet: The Kubernetes Node Agent.
Sep 22 20:00:04 oncall-lab systemd[1]: kubelet.service: Main process exited, code=exited, status=1/FAILURE
Sep 22 20:00:04 oncall-lab systemd[1]: kubelet.service: Failed with result 'exit-code'.
```

The journal prints the whole line: running with swap on is not supported.

</details>

</details>

<details>
<summary><b>Decision 3 of 5</b>: open it when you have found the best move</summary>

**kubelet refuses to run with swap on. Confirm it.**

<details>
<summary><b>A.</b> <code>sudo systemctl stop kubelet</code></summary>

**Not this one.**

Stops the restart loop and keeps the node NotReady. The cause is swap, not kubelet.

</details>

<details>
<summary><b>B.</b> <code>free -h</code></summary>

**Works, but there is a quicker move.**

```console
$ free -h
               total        used        free      shared  buff/cache   available
Mem:           5.8Gi       1.3Gi       2.0Gi       4.1Mi       2.8Gi       4.5Gi
Swap:          4.0Gi        12Mi       4.0Gi
```

The Swap: line shows there is swap, but not where it comes from.

</details>

<details>
<summary><b>C.</b> <code>swapon --show</code></summary>

**Best move.**

```console
$ swapon --show
NAME      TYPE SIZE  USED PRIO
/swap.img file   4G 12.3M   -2
```

`swapon --show` lists active swap: /swap.img, 4G.

</details>

</details>

<details>
<summary><b>Decision 4 of 5</b>: open it when you have found the best move</summary>

**Fix it - and make the fix survive a reboot.**

<details>
<summary><b>A.</b> <code>sudo rm /swap.img</code></summary>

**Not this one.**

Deleting a swap file that is in use and still listed in fstab: errors at boot, and nothing fixed now.

</details>

<details>
<summary><b>B.</b> <code>sudo swapoff -a</code></summary>

**Not this one.**

```console
$ sudo swapoff -a
(no output)
```

Fixes it now. At the next boot /etc/fstab turns swap back on and the node goes NotReady again.

</details>

<details>
<summary><b>C.</b> sudo swapoff -a, comment /swap.img in /etc/fstab, check</summary>

**Best move.**

```console
$ sudo swapoff -a

$ sudo sed -i 's|^/swap.img|#/swap.img|' /etc/fstab

$ grep swap /etc/fstab
#/swap.img	none	swap	sw	0	0
```

`swapoff -a` fixes it now; commenting the line in /etc/fstab keeps it off at the next boot.

</details>

</details>

<details>
<summary><b>Decision 5 of 5</b>: open it when you have found the best move</summary>

**Swap is off. Get kubelet up and confirm the node registered.**

<details>
<summary><b>A.</b> <code>sleep 15; systemctl is-active kubelet</code></summary>

**Works, but there is a quicker move.**

```console
$ sleep 15; systemctl is-active kubelet
active
```

The automatic restart would get there too - slower, and is-active alone does not show the registration.

</details>

<details>
<summary><b>B.</b> <code>sudo systemctl reset-failed kubelet</code></summary>

**Not this one.**

```console
$ sudo systemctl reset-failed kubelet
(no output)
```

It was never failed, only restarting. Nothing to reset.

</details>

<details>
<summary><b>C.</b> <code>sudo systemctl restart kubelet</code><br><code>systemctl status kubelet --no-pager | head -4</code><br><code>journalctl -u kubelet --no-pager -n 5</code></summary>

**Best move.**

```console
$ sudo systemctl restart kubelet

$ systemctl status kubelet --no-pager | head -4
● kubelet.service - kubelet: The Kubernetes Node Agent
     Loaded: loaded (/usr/lib/systemd/system/kubelet.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-09-22 20:00:20 UTC; 3s ago
 Invocation: a6f62d468d03b70508223dea431858be

$ journalctl -u kubelet --no-pager -n 5
Sep 22 20:00:20 oncall-lab systemd[1]: Stopped kubelet.service - kubelet: The Kubernetes Node Agent.
Sep 22 20:00:20 oncall-lab kubelet[17394]: Flag --container-runtime-endpoint has been deprecated, This parameter should be set via the config file sp…
Sep 22 20:00:20 oncall-lab kubelet[17394]: I0922 kubelet.go:2417] "Skipping pod synchronization" err="PLEG is not healthy"
Sep 22 20:00:20 oncall-lab kubelet[17394]: I0922 kubelet_node_status.go:75] "Successfully registered node" node="oncall-lab"
Sep 22 20:00:20 oncall-lab systemd[1]: Started kubelet.service - kubelet: The Kubernetes Node Agent.
```

Restart now instead of waiting, check active (running), and the journal says Successfully registered node.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** Swap was on (/swap.img) and kubelet refuses to run with swap; Restart=always kept it in activating (auto-restart) forever.

**The fix.** `sudo swapoff -a`, comment /swap.img in /etc/fstab, restart kubelet.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/node-notready/?utm_source=github&utm_campaign=repo)
