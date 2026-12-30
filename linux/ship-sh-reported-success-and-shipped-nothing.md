# ship.sh reported success and shipped nothing

Linux · 5 decisions · about 4 min

> **ticket** · post-incident
>
> **ship.sh reported success and shipped nothing**
>
> The nightly release script said "release complete", exit 0 - but the build had failed and the servers kept the old version for six hours.

Decision 1 of 5. Choose, then open your choice.

**Reproduce it.**

<details>
<summary><b>A.</b> <code>cd ~/oncall-lab/labs/1a-linux/bash</code><br><code>cat ship.sh</code><br><code>./ship.sh; echo "exit=$?"</code></summary>

**Best move.**

```console
$ cd ~/oncall-lab/labs/1a-linux/bash

$ cat ship.sh
#!/usr/bin/env bash
set -e

BUILD_DIR=/home/learner/oncall-lab/labs/1a-linux/bash
cd $BUILD_DIR

# build, keeping a log
./build.sh | tee build.log

ship() {
...

ship
echo "release complete"

$ ./ship.sh; echo "exit=$?"
error: unresolved symbol in orders-api
compiling...
ls: cannot access '*.txt': No such file or directory
shipping
release complete
exit=0
```

Read the script, then run it: the build error is printed, and still "release complete", exit=0.

</details>

<details>
<summary><b>B.</b> <code>bash -x ~/oncall-lab/labs/1a-linux/bash/ship.sh 2&gt;&amp;1 | tail -5</code></summary>

**Works, but there is a quicker move.**

```console
$ bash -x ~/oncall-lab/labs/1a-linux/bash/ship.sh 2>&1 | tail -5
+ local artifact=
+ echo 'shipping '
shipping
+ echo 'release complete'
release complete
```

The trace shows each command, but the plain run with its exit code is the reproduction.

</details>

<details>
<summary><b>C.</b> <code>echo $?</code></summary>

**Not this one.**

```console
$ echo $?
0
```

\$? is the status of YOUR last command, not of last night's run.

</details>

<details>
<summary><b>Decision 2 of 5</b>: open it when you have found the best move</summary>

**Build error printed, exit 0. Find the bugs.**

<details>
<summary><b>A.</b> <code>bash -x ./ship.sh 2&gt;&amp;1 | head -8</code></summary>

**Works, but there is a quicker move.**

```console
$ bash -x ./ship.sh 2>&1 | head -8
+ set -e
+ BUILD_DIR=/home/learner/oncall-lab/labs/1a-linux/bash
+ cd /home/learner/oncall-lab/labs/1a-linux/bash
+ ./build.sh
error: unresolved symbol in orders-api
+ tee build.log
compiling...
+ ship
```

Shows what runs, not what is wrong with it.

</details>

<details>
<summary><b>B.</b> <code>bash -n ship.sh</code></summary>

**Not this one.**

```console
$ bash -n ship.sh
(no output)
```

Syntax check only. The script is valid bash; its bugs are in what it does.

</details>

<details>
<summary><b>C.</b> <code>shellcheck ship.sh</code></summary>

**Best move.**

```console
$ shellcheck ship.sh
In ship.sh line 11:
  local artifact=$(ls *.txt | head -1)
        ^------^ SC2155 (warning): Declare and assign separately to avoid masking return values.
                   ^------^ SC2012 (info): Use find instead of ls to better handle non-alphanumeric filenames.
                      ^-- SC2035 (info): Use ./*glob* or -- *glob* so names with dashes won't become options.

For more information:
  https://www.shellcheck.net/wiki/SC2155 -- Declare and assign separately to ...
  https://www.shellcheck.net/wiki/SC2012 -- Use find instead of ls to better ...
  https://www.shellcheck.net/wiki/SC2035 -- Use ./*glob* or -- *glob* so name...
```

shellcheck finds the local x=\$(...) that hides a failure (SC2155) and the parsed ls (SC2012, SC2035). Nothing about the pipe.

</details>

</details>

<details>
<summary><b>Decision 3 of 5</b>: open it when you have found the best move</summary>

**shellcheck is silent about the reason. Why does a failed build still give exit 0?**

<details>
<summary><b>A.</b> set -e should have caught it - it must be broken</summary>

**Not this one.**

```console
$ bash -c 'set -e; false | tee /dev/null; echo "exit=$?"'
exit=0
```

set -e works as designed: the pipeline returned 0. It needs pipefail.

</details>

<details>
<summary><b>B.</b> The build is piped into tee; without pipefail the pipeline's status is tee's 0</summary>

**Best move.**

```console
$ report the build is piped into tee, so without pipefail the pipeline status is tee exit 0
Filed: the build is piped into tee, so without pipefail the pipeline status is tee exit 0
```

set -e only sees the status of the whole pipeline = its last command. tee succeeded.

</details>

<details>
<summary><b>C.</b> Check PIPESTATUS on a toy pipeline</summary>

**Works, but there is a quicker move.**

```console
$ bash -c 'false | tee /dev/null; echo ${PIPESTATUS[@]}'
1 0
```

Proves it: 1 0 - the first command failed, the pipeline did not. Good, but you still have to file it.

</details>

</details>

<details>
<summary><b>Decision 4 of 5</b>: open it when you have found the best move</summary>

**Fix it: fail on a failed build, safe with spaces, shellcheck clean.**

<details>
<summary><b>A.</b> Add || true so the build error is only logged</summary>

**Not this one.**

The opposite of the fix: it hides the failure on purpose.

</details>

<details>
<summary><b>B.</b> Only add pipefail</summary>

**Not this one.**

Fixes the exit code; the unquoted cd, the local and the ls bugs stay, and shellcheck still complains.

</details>

<details>
<summary><b>C.</b> Rewrite: set -euo pipefail; cd "$BUILD_DIR" || exit 1; local split from the assignment; find instead of ls</summary>

**Best move.**

```console
$ cat > ship.sh <<'EOF' ...

$ shellcheck ship.sh && echo "shellcheck clean"
shellcheck clean
```

All four bugs, also the one shellcheck did not name: pipefail, a guarded quoted cd, `local x` then `x=$(...)`, and no ls parsing. shellcheck is clean.

</details>

</details>

<details>
<summary><b>Decision 5 of 5</b>: open it when you have found the best move</summary>

**Prove it fails correctly now.**

<details>
<summary><b>A.</b> <code>bash -n ship.sh &amp;&amp; echo "syntax ok"</code></summary>

**Not this one.**

```console
$ bash -n ship.sh && echo "syntax ok"
syntax ok
```

Syntax ok proves nothing about the exit code.

</details>

<details>
<summary><b>B.</b> <code>shellcheck ship.sh</code></summary>

**Not this one.**

```console
$ shellcheck ship.sh
(no output)
```

Clean lint is not a test run. Run it.

</details>

<details>
<summary><b>C.</b> <code>./ship.sh; echo "exit=$?"</code></summary>

**Best move.**

```console
$ ./ship.sh; echo "exit=$?"
error: unresolved symbol in orders-api
compiling...
exit=1
```

The build fails and so does the script: exit=1, no "release complete".

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** The build was piped into tee: without pipefail a pipeline returns its last command's status (tee = 0), so set -e never fired.

**The fix.** set -euo pipefail, `cd "$DIR" || exit 1`, quote variables, split `local` from the assignment.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/ship-sh-reported-success-and-shipped-nothing/?utm_source=github&utm_campaign=repo)
