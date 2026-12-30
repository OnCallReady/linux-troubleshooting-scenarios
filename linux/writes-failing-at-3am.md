# Writes failing at 3am

Linux · 5 decisions · about 4 min

> **P2** · pager, 03:12
>
> **batch job: No space left on device on /data/uploads**
>
> "df says 100% but I can write to it as root just fine, so I don't think the disk is really full??" - the previous on-call.

Decision 1 of 5. Choose, then open your choice.

**Writes fail with No space left on device. First command?**

<details>
<summary><b>A.</b> <code>df -h /data</code></summary>

**Best move.**

```console
$ df -h /data
Filesystem      Size  Used Avail Use% Mounted on
/dev/vdb1        50G   49G     0 100% /data
```

/data: 100% used, Avail 0.

</details>

<details>
<summary><b>B.</b> <code>df -h</code></summary>

**Works, but there is a quicker move.**

```console
$ df -h
Filesystem                         Size  Used Avail Use% Mounted on
tmpfs                              593M  1.4M  592M   1% /run
/dev/mapper/ubuntu--vg-ubuntu--lv   19G  7.7G  9.5G  45% /
tmpfs                              2.9G     0  2.9G   0% /dev/shm
tmpfs                              5.0M     0  5.0M   0% /run/lock
/dev/vda2                          2.0G  186M  1.7G  11% /boot
/dev/vdb1                           50G   49G     0 100% /data
/dev/vdc1                          2.0G  754M  1.2G  39% /srv/cache
/dev/vda1                          1.1G  6.3M  1.1G   1% /boot/efi
tmpfs                              593M   12K  593M   1% /run/user/1000
```

Every filesystem - the same line, with noise around it.

</details>

<details>
<summary><b>C.</b> <code>sudo rm -rf /data/uploads/*</code></summary>

**Not this one.**

Deleting the job's data before you know what fills the disk.

</details>

<details>
<summary><b>Decision 2 of 5</b>: open it when you have found the best move</summary>

**Full - yet the note says root can still write. Check that.**

<details>
<summary><b>A.</b> <code>sudo chmod 777 /data/uploads</code></summary>

**Not this one.**

ENOSPC is not a permission error. Opening the directory changes nothing.

</details>

<details>
<summary><b>B.</b> <code>df -i /data</code></summary>

**Works, but there is a quicker move.**

```console
$ df -i /data
Filesystem      Inodes IUsed   IFree IUse% Mounted on
/dev/vdb1      3276800    21 3276779    1% /data
```

Inodes are the first of the three "no space" causes and worth a look - here they are fine.

</details>

<details>
<summary><b>C.</b> <code>echo test &gt; /data/uploads/test.txt</code><br><code>sudo bash -c "echo test &gt; /data/uploads/root-test.txt" &amp;&amp; echo "root can write"</code></summary>

**Best move.**

```console
$ echo test > /data/uploads/test.txt
bash: echo: write error: No space left on device

$ sudo bash -c "echo test > /data/uploads/root-test.txt" && echo "root can write"
root can write
```

As you: No space left. As root: works. That asymmetry points at the reserved blocks.

</details>

</details>

<details>
<summary><b>Decision 3 of 5</b>: open it when you have found the best move</summary>

**You fail, root succeeds. Why?**

<details>
<summary><b>A.</b> <code>sudo tune2fs -l /dev/vdb1</code></summary>

**Works, but there is a quicker move.**

```console
$ sudo tune2fs -l /dev/vdb1
...
Filesystem volume name:   <none>
...
Block count:              13107200
Reserved block count:     655360
Free blocks:              393214
...
```

The same number, buried in 50 lines.

</details>

<details>
<summary><b>B.</b> <code>mount | grep /data</code></summary>

**Not this one.**

```console
$ mount | grep /data
/dev/vdb1 on /data type ext4 (rw,relatime)
```

It is mounted rw, which you knew. The reserve is a filesystem setting - tune2fs shows it.

</details>

<details>
<summary><b>C.</b> <code>sudo tune2fs -l /dev/vdb1 | grep -i "reserved block count"</code></summary>

**Best move.**

```console
$ sudo tune2fs -l /dev/vdb1 | grep -i "reserved block count"
Reserved block count:     655360
```

ext4 keeps 5% of the blocks for root (655360 here). Avail 0 for you, room left for root.

</details>

</details>

<details>
<summary><b>Decision 4 of 5</b>: open it when you have found the best move</summary>

**The reserve explains root. What actually fills /data?**

<details>
<summary><b>A.</b> <code>sudo find /data -size +500M -exec ls -lh {} \;</code></summary>

**Works, but there is a quicker move.**

```console
$ sudo find /data -size +500M -exec ls -lh {} \;
-rw-r--r-- 1 appuser appuser 40G Sep 14 17:43 /data/app/debug.log
-rw-r----- 1 root backup 900M Jun 30 20:00 /data/backups/orders-2026-06-30.tar.gz
-rw-r----- 1 root backup 650M Jul 31 20:00 /data/backups/orders-2026-07-31.tar.gz
-rw-r----- 1 root backup 5.7G May 31 20:00 /data/backups/orders-2026-05-31.tar.gz
```

Finds big single files, not where the space goes per directory.

</details>

<details>
<summary><b>B.</b> <code>sudo du -xh /data --max-depth=2 | sort -h | tail -4</code><br><code>sudo ls -lh /data/backups</code></summary>

**Best move.**

```console
$ sudo du -xh /data --max-depth=2 | sort -h | tail -4
8.0K	/data/uploads
7.2G	/data/backups
41G	/data/app
48G	/data

$ sudo ls -lh /data/backups
total 7.2G
-rw-r----- 1 root backup 5.7G May 31 20:00 orders-2026-05-31.tar.gz
-rw-r----- 1 root backup 900M Jun 30 20:00 orders-2026-06-30.tar.gz
-rw-r----- 1 root backup 650M Jul 31 20:00 orders-2026-07-31.tar.gz
```

`du -x` per directory: 7.2G of backups - three monthly tarballs, months old. (The 40G in /data/app is the debug.log a running program still writes: a second problem.)

</details>

<details>
<summary><b>C.</b> <code>du -sh /data/*</code></summary>

**Not this one.**

```console
$ du -sh /data/*
du: cannot read directory '/data/backups': Permission denied
du: cannot read directory '/data/lost+found': Permission denied
41G	/data/app
4.0K	/data/backups
4.0K	/data/lost+found
8.0K	/data/uploads
```

Without sudo you cannot look into the backups: Permission denied, and 4.0K instead of the real size.

</details>

</details>

<details>
<summary><b>Decision 5 of 5</b>: open it when you have found the best move</summary>

**Free the space properly, and make the volume less prone to it.**

<details>
<summary><b>A.</b> <code>sudo rm /data/backups/orders-2026-05-31.tar.gz /data/backups/orders-2026-06-30.tar.gz /data/backups/orders-2026-07-31.tar.gz</code><br><code>sudo tune2fs -m 1 /dev/vdb1</code><br><code>df -h /data</code></summary>

**Best move.**

```console
$ sudo rm /data/backups/orders-2026-05-31.tar.gz /data/backups/orders-2026-06-30.tar.gz /data/backups/orders-2026-07-31.tar.gz

$ sudo tune2fs -m 1 /dev/vdb1
tune2fs 1.47.2 (1-Jan-2025)
Setting reserved blocks percentage to 1% (131072 blocks)

$ df -h /data
Filesystem      Size  Used Avail Use% Mounted on
/dev/vdb1        50G   42G  8.2G  84% /data
```

Remove the old tarballs; 1% reserve on a data volume (keep 5% on /); df shows real space.

</details>

<details>
<summary><b>B.</b> <code>sudo tune2fs -m 0 /dev/vdb1</code></summary>

**Not this one.**

0% removes root's emergency room completely. 1% on a data volume is the usual compromise.

</details>

<details>
<summary><b>C.</b> <code>sudo rm -rf /data/app</code></summary>

**Not this one.**

That is the live application's data, not the leftovers.

</details>

</details>

<details>
<summary><b>Spoiler</b>: root cause and fix</summary>

**Root cause.** Old backup tarballs took the last free space on /data; the ext4 5% root reserve is why root could still write while everyone else got ENOSPC.

**The fix.** Delete the old tarballs, `tune2fs -m 1` on the data volume, check df.

</details>

---

[Play this incident in the browser](https://oncallready.dev/incidents/writes-failing-at-3am/?utm_source=github&utm_campaign=repo)
