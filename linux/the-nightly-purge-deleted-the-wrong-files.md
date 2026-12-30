# The nightly purge deleted the wrong files

Linux · 4 decisions · about 3 min

> **ticket** · morning
>
> **purge.sh deleted week-old files from its own directory**
>
> Including keep/contract-2024.pdf (restored from backup). purge.conf clearly says SPOOL=.../purge/spool. Do not run the script for real until you know where it will run.

Decision 1 of 4. Choose, then open your choice.

**Look before anything else.**

<details>
<summary><b>A.</b> <code>cd ~/oncall-lab/labs/1a-linux/bash/purge</code><br><code>cat purge.sh purge.conf</code></summary>

**Best move.**

```console
$ cd ~/oncall-lab/labs/1a-linux/bash/purge

$ cat purge.sh purge.conf
#!/usr/bin/env bash
set -u

SPOOL=""
MAX_AGE_DAYS=7

# load settings
cat "$(dirname "$0")/purge.conf" | while IFS="=" read -r key value; do
  case "$key" in
    SPOOL) SPOOL=$value ;;
...
# purge settings
SPOOL=/home/learner/oncall-lab/labs/1a-linux/bash/purge/spool
MAX_AGE_DAYS=7
```

The config is right; the settings loop is fed by `cat ... | while read`.

</details>

<details>
<summary><b>B.</b> <code>~/oncall-lab/labs/1a-linux/bash/purge/purge.sh</code></summary>

**Not this one.**

Running it is how it deleted the wrong files. Not until you know where it runs.

</details>

<details>
<summary><b>C.</b> <code>shellcheck ~/oncall-lab/labs/1a-linux/bash/purge/purge.sh</code></summary>

**Works, but there is a quicker move.**

```console
$ shellcheck ~/oncall-lab/labs/1a-linux/bash/purge/purge.sh
...
    SPOOL) SPOOL=$value ;;
           ^---^ SC2030 (info): Modification of SPOOL is local (to subshell caused by pipeline).
...
                  ^----------^ SC2030 (info): Modification of MAX_AGE_DAYS is local (to subshell caused by pipeline).
...
cd "$SPOOL"
^---------^ SC2164 (warning): Use 'cd ... || exit' or 'cd ... || return' in case cd fails.
    ^----^ SC2031 (info): SPOOL was modified in a subshell. That change might be lost.
...
cd "$SPOOL" || exit
...
                        ^-----------^ SC2031 (info): MAX_AGE_DAYS was modified in a subshell. That change might be lost.
...
```

SC2030 and SC2031 say it: SPOOL was modified in a subshell, that change might be lost. And the cd is unguarded. A strong hint, but not where find would run.

</details>

<details>
<summary><b>Decision 2 of 4</b>: open it when you have found the best move</summary>

**Watch what it really does - safely.**

<details>
<summary><b>A.</b> <code>cd /tmp &amp;&amp; bash -x ~/oncall-lab/labs/1a-linux/bash/purge/purge.sh; cd -</code></summary>

**Best move.**

```console
$ cd /tmp && bash -x ~/oncall-lab/labs/1a-linux/bash/purge/purge.sh; cd -
...
+ SPOOL=
...
+ cat /home/learner/oncall-lab/labs/1a-linux/bash/purge/purge.conf
...
+ SPOOL=/home/learner/oncall-lab/labs/1a-linux/bash/purge/spool
...
+ cd ''
/home/learner/oncall-lab/labs/1a-linux/bash/purge/purge.sh: line 15: cd: null directory
+ find . -type f -mtime +7 -print -delete
/home/learner/oncall-lab/labs/1a-linux/bash/purge
```

Traced from a harmless directory (/tmp): SPOOL is set inside the loop, and after the loop it is empty (a pipe runs the loop in a subshell): cd "" fails (null directory), nothing stops the script, and find runs where you are.

</details>

<details>
<summary><b>B.</b> <code>bash -n purge.sh</code></summary>

**Not this one.**

```console
$ bash -n purge.sh
(no output)
```

Syntax check only - the script is valid.

</details>

<details>
<summary><b>C.</b> <code>bash -x ./purge.sh</code></summary>

**Not this one.**

In its own directory that is the bug: it deletes the old files right here.

</details>

</details>

<details>
<summary><b>Decision 3 of 4</b>: open it when you have found the best move</summary>

**The pipe ran the loop in a subshell; SPOOL never got out. Fix the script.**

<details>
<summary><b>A.</b> Add shopt -s lastpipe</summary>

**Works, but there is a quicker move.**

Works in a script (the last pipe element runs in this shell) - but the next empty value would still delete the wrong files. Add the guards.

</details>

<details>
<summary><b>B.</b> export SPOOL inside the loop</summary>

**Not this one.**

export passes a variable down to children, never up from a subshell to its parent.

</details>

<details>
<summary><b>C.</b> while read ... done &lt; purge.conf; ${SPOOL:?}; cd "$SPOOL" || exit 1; find "$SPOOL"; shellcheck</summary>

**Best move.**

```console
$ cat > purge.sh <<'EOF' ...

$ shellcheck purge.sh
```

A redirect keeps the loop in this shell; \${SPOOL:?} refuses an empty value; the cd is guarded; find gets an absolute path.

</details>

</details>

<details>
<summary><b>Decision 4 of 4</b>: open it when you have found the best move</summary>

**Prove the fixed script deletes only the old spool files.**

<details>
<summary><b>A.</b> <code>./purge.sh</code></summary>

**Works, but there is a quicker move.**

```console
$ ./purge.sh
/home/learner/oncall-lab/labs/1a-linux/bash/purge/spool/upload-0912.bin
/home/learner/oncall-lab/labs/1a-linux/bash/purge/spool/upload-0915.bin
```

Runs it for real - fine now, but silent about where it ran. The trace proves it.

</details>

<details>
<summary><b>B.</b> <code>bash -x ./purge.sh 2&gt;&amp;1 | grep -E "^\+ (cd|find)"</code><br><code>ls -R</code></summary>

**Best move.**

```console
$ bash -x ./purge.sh 2>&1 | grep -E "^\+ (cd|find)"
+ cd /home/learner/oncall-lab/labs/1a-linux/bash/purge/spool
+ find /home/learner/oncall-lab/labs/1a-linux/bash/purge/spool -type f -mtime +7 -print -delete

$ ls -R
.:
README  keep  purge.conf  purge.sh  spool

./keep:
contract-2024.pdf  invoice-template.odt

./spool:
upload-0921.bin  upload-0922.bin
```

The trace: cd and find get the spool path; ls -R: keep/ and README untouched.

</details>

<details>
<summary><b>C.</b> <code>echo "SPOOL=$SPOOL"</code></summary>

**Not this one.**

```console
$ echo "SPOOL=$SPOOL"
SPOOL=
```

SPOOL lives in the script's shell, not yours: empty here proves nothing.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** The settings loop was fed by cat through a pipe, so it ran in a subshell and SPOOL stayed empty; cd "" went nowhere, nothing stopped the script, and find deleted in the script's own directory.

**The fix.** `done < purge.conf`, `${SPOOL:?}`, `cd "$SPOOL" || exit 1`, absolute path to find.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/the-nightly-purge-deleted-the-wrong-files/?utm_source=github&utm_campaign=repo)
